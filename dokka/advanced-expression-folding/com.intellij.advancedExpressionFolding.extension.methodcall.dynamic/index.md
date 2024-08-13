//[advanced-expression-folding](../../index.md)/[com.intellij.advancedExpressionFolding.extension.methodcall.dynamic](index.md)

# Package-level declarations

## Types

| Name | Summary |
|---|---|
| [Action](-action/index.md) | [main]<br>enum [Action](-action/index.md) : [Enum](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-enum/index.html)&lt;[Action](-action/index.md)&gt; |
| [AddDynamicMethodFoldingIntention](-add-dynamic-method-folding-intention/index.md) | [main]<br>class [AddDynamicMethodFoldingIntention](-add-dynamic-method-folding-intention/index.md) : IntentionAction |
| [ConfigurationParser](-configuration-parser/index.md) | [main]<br>object [ConfigurationParser](-configuration-parser/index.md) : [IDynamicDataProvider](-i-dynamic-data-provider/index.md) |
| [DynamicExt](-dynamic-ext/index.md) | [main]<br>object [DynamicExt](-dynamic-ext/index.md) |
| [DynamicMethodCall](-dynamic-method-call/index.md) | [main]<br>class [DynamicMethodCall](-dynamic-method-call/index.md)(val data: [DynamicMethodCallData](-dynamic-method-call-data/index.md)) : [AbstractMethodCall](../com.intellij.advancedExpressionFolding.extension.methodcall/-abstract-method-call/index.md) |
| [DynamicMethodCallData](-dynamic-method-call-data/index.md) | [main]<br>data class [DynamicMethodCallData](-dynamic-method-call-data/index.md)(val map: [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)&gt;) |
| [IDynamicDataProvider](-i-dynamic-data-provider/index.md) | [main]<br>interface [IDynamicDataProvider](-i-dynamic-data-provider/index.md) |

## Functions

| Name | Summary |
|---|---|
| [showRenameDialog](show-rename-dialog.md) | [main]<br>fun [MethodName](../com.intellij.advancedExpressionFolding.extension.methodcall/-method-name/index.md).[showRenameDialog](show-rename-dialog.md)(): [Pair](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-pair/index.html)&lt;[Action](-action/index.md), [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)&gt;? |
