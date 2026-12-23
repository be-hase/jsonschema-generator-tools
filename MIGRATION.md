# Migration guide

## From v1 to v2

v2 moves to [victools/jsonschema-generator](https://github.com/victools/jsonschema-generator) 5 and Jackson 3.
The Gradle DSL has not changed, but the generated schemas can, and a `ModuleProvider` may need code changes.

Java 17 or later is still required, as in v1.

| If you... | What to do |
|---|---|
| implement a `ModuleProvider` | [Update it to Jackson 3](#custom-moduleprovider) if it uses Jackson classes |
| set `jacksonEnabled = true` and use `@JsonNaming` | [Switch to the Jackson 3 annotation](#jsonnaming-from-jackson-2-is-ignored) |
| have `LocalDateTime` fields and enable `STANDARD_FORMATS` or `EXTRA_OPEN_API_FORMAT_VALUES` | [Check the `format`](#localdatetime-no-longer-has-a-format) |
| read files or environment variables in a `ModuleProvider` | [Pass the values through `customConfigs`](#generatejsonschema-can-be-up-to-date) |

Some of these changes do not fail the build.
Generate the schemas with v1 and v2 and compare `build/json-schemas` before you publish them.

### Versions

Update the plugin and the libraries together.

```kotlin
plugins {
    id("dev.hsbrysk.jsonschema-generator") version "2.0.0"
}
dependencies {
    // Only the ones you use
    implementation("dev.hsbrysk.jsonschema:jsonschema-module-provider:2.0.0")
    jsonschemaGenerator("dev.hsbrysk.jsonschema:jsonschema-module-kotlin:2.0.0")
}
```

If you also depend on `com.github.victools` artifacts directly, update them to 5.x.

### Custom `ModuleProvider`

The `ModuleProvider` interface and the `META-INF/services` file are the same as in v1.
What you need to change depends on what your module does.

**It does not use Jackson classes.** No code change is needed. The `SecretStringModule` example in the
[README](README.md#advanced-and-flexible-configuration-using-serviceloader) is one of these.

**It uses Jackson classes**, for example to build an `ObjectNode` for a custom definition.
Change the imports from `com.fasterxml.jackson.databind` / `com.fasterxml.jackson.core` to
`tools.jackson.databind` / `tools.jackson.core`, then recompile against `jsonschema-module-provider` 2.0.0.

```diff
-import com.fasterxml.jackson.databind.node.ObjectNode;
+import tools.jackson.databind.node.ObjectNode;

 builder.forTypesInGeneral().withCustomDefinitionProvider((type, context) -> {
     if (type.getErasedType() != SecretString.class) {
         return null;
     }
     ObjectNode node = context.getGeneratorConfig().createObjectNode();
     node.put("type", "string");
     node.put("format", "password");
     return new CustomDefinition(node);
 });
```

A provider that was compiled for v1 and not updated fails in `generateJsonSchema` with an error like this:

```text
'com.fasterxml.jackson.databind.node.ObjectNode com.github.victools.jsonschema.generator.SchemaGeneratorConfig.createObjectNode()'
```

Jackson 3 also renames some methods and classes, such as `asText()` to `asString()` and `TextNode` to `StringNode`.
See the [Jackson 3 migration guide](https://github.com/FasterxML/jackson/blob/main/jackson3/MIGRATING_TO_JACKSON_3.md).

**It uses `JacksonModule` from victools.** Use `JacksonSchemaModule` instead. The old name still works, but it is
deprecated for removal.

### `@JsonNaming` from Jackson 2 is ignored

This applies when `jacksonEnabled = true`. The Jackson module now looks for
`tools.jackson.databind.annotation.JsonNaming`. It ignores the Jackson 2 annotation
(`com.fasterxml.jackson.databind.annotation.JsonNaming`) **without an error**, so a property such as `user_name`
becomes `userName` in the schema.

```diff
-import com.fasterxml.jackson.databind.PropertyNamingStrategies;
-import com.fasterxml.jackson.databind.annotation.JsonNaming;
+import tools.jackson.databind.PropertyNamingStrategies;
+import tools.jackson.databind.annotation.JsonNaming;

 @JsonNaming(PropertyNamingStrategies.SnakeCaseStrategy.class)
 public record User(String userName) {}
```

If your application has to stay on Jackson 2, set the names with `@JsonProperty`, or stay on v1.

Annotations in `com.fasterxml.jackson.annotation`, such as `@JsonProperty`, keep their package in Jackson 3 and
need no change.

### `LocalDateTime` no longer has a `format`

With `Option.STANDARD_FORMATS` or `Option.EXTRA_OPEN_API_FORMAT_VALUES` enabled, v1 generated
`"format": "date-time"` for `java.time.LocalDateTime`. v2 generates only `"type": "string"`, because `date-time`
requires a time zone offset. `OffsetDateTime`, `ZonedDateTime` and `Instant` still have the format.

To keep the v1 output, add this to a module that you provide through a `ModuleProvider`:

```java
builder.forTypesInGeneral().withStringFormatResolver(scope ->
        scope.getType().getErasedType() == LocalDateTime.class ? "date-time" : null);
```

### `generateJsonSchema` can be up to date

In v1, `generateJsonSchema` ran every time. In v2, Gradle skips it when the classpath and the plugin configuration
have not changed. Files and environment variables that a `ModuleProvider` reads by itself are not tracked, so pass
such values through `customConfigs`, or run the task with `--rerun`.
