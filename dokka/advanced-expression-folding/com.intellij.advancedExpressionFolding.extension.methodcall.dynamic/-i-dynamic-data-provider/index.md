//[advanced-expression-folding](../../../index.md)/[com.intellij.advancedExpressionFolding.extension.methodcall.dynamic](../index.md)/[IDynamicDataProvider](index.md)

# IDynamicDataProvider

interface [IDynamicDataProvider](index.md)

#### Inheritors

| |
|---|
| [ConfigurationParser](../-configuration-parser/index.md) |

## Properties

| Name | Summary |
|---|---|
| [objectMapper](object-mapper.md) | [main]<br>open val [objectMapper](object-mapper.md): ObjectMapper |

## Functions

| Name | Summary |
|---|---|
| [parse](parse.md) | [main]<br>abstract fun [parse](parse.md)(): [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[DynamicMethodCall](../-dynamic-method-call/index.md)&gt; |
| [parseToml](parse-toml.md) | [main]<br>open fun [parseToml](parse-toml.md)(text: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)): [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[DynamicMethodCall](../-dynamic-method-call/index.md)&gt; |
