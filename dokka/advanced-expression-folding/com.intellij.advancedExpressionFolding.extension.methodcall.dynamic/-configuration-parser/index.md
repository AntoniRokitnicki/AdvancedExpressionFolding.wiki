//[advanced-expression-folding](../../../index.md)/[com.intellij.advancedExpressionFolding.extension.methodcall.dynamic](../index.md)/[ConfigurationParser](index.md)

# ConfigurationParser

[main]\
object [ConfigurationParser](index.md) : [IDynamicDataProvider](../-i-dynamic-data-provider/index.md)

## Properties

| Name | Summary |
|---|---|
| [objectMapper](../-i-dynamic-data-provider/object-mapper.md) | [main]<br>open val [objectMapper](../-i-dynamic-data-provider/object-mapper.md): ObjectMapper |

## Functions

| Name | Summary |
|---|---|
| [addOrUpdateMethod](add-or-update-method.md) | [main]<br>fun [addOrUpdateMethod](add-or-update-method.md)(methodName: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), newName: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)) |
| [parse](parse.md) | [main]<br>open override fun [parse](parse.md)(): [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[DynamicMethodCall](../-dynamic-method-call/index.md)&gt; |
| [parseToml](../-i-dynamic-data-provider/parse-toml.md) | [main]<br>open fun [parseToml](../-i-dynamic-data-provider/parse-toml.md)(text: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)): [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[DynamicMethodCall](../-dynamic-method-call/index.md)&gt; |
| [remove](remove.md) | [main]<br>fun [remove](remove.md)(methodName: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)) |
