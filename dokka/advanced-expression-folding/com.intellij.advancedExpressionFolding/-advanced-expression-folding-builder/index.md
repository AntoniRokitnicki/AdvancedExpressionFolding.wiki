//[advanced-expression-folding](../../../index.md)/[com.intellij.advancedExpressionFolding](../index.md)/[AdvancedExpressionFoldingBuilder](index.md)

# AdvancedExpressionFoldingBuilder

[main]\
class [AdvancedExpressionFoldingBuilder](index.md)(config: [AdvancedExpressionFoldingSettings.IConfig](../-advanced-expression-folding-settings/-i-config/index.md) = getInstance().state) : FoldingBuilderEx, [AdvancedExpressionFoldingSettings.IConfig](../-advanced-expression-folding-settings/-i-config/index.md)

## Constructors

| | |
|---|---|
| [AdvancedExpressionFoldingBuilder](-advanced-expression-folding-builder.md) | [main]<br>constructor(config: [AdvancedExpressionFoldingSettings.IConfig](../-advanced-expression-folding-settings/-i-config/index.md) = getInstance().state) |

## Properties

| Name | Summary |
|---|---|
| [globalOn](../-advanced-expression-folding-settings/-i-config/global-on.md) | [main]<br>open override var [globalOn](../-advanced-expression-folding-settings/-i-config/global-on.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [memoryImprovement](../-advanced-expression-folding-settings/-i-config/memory-improvement.md) | [main]<br>open override val [memoryImprovement](../-advanced-expression-folding-settings/-i-config/memory-improvement.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [testDataFoldingDiff](../-advanced-expression-folding-settings/-i-config/test-data-folding-diff.md) | [main]<br>open override val [testDataFoldingDiff](../-advanced-expression-folding-settings/-i-config/test-data-folding-diff.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |

## Functions

| Name | Summary |
|---|---|
| [buildFoldRegions](build-fold-regions.md) | [main]<br>open override fun [buildFoldRegions](build-fold-regions.md)(element: PsiElement, document: Document, quick: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)): [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;FoldingDescriptor&gt;<br>open override fun [buildFoldRegions](index.md#123865862%2FFunctions%2F1324163850)(@NotNullp0: @NotNullASTNode, @NotNullp1: @NotNullDocument): @NotNull[Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;FoldingDescriptor&gt; |
| [getPlaceholderText](get-placeholder-text.md) | [main]<br>open override fun [getPlaceholderText](get-placeholder-text.md)(astNode: ASTNode): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)?<br>@Nullable<br>open fun [getPlaceholderText](index.md#289093622%2FFunctions%2F1324163850)(@NotNullp0: @NotNullASTNode, @NotNullp1: @NotNullTextRange): @Nullable[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)? |
| [isCollapsedByDefault](is-collapsed-by-default.md) | [main]<br>open override fun [isCollapsedByDefault](is-collapsed-by-default.md)(astNode: ASTNode): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)<br>open fun [isCollapsedByDefault](index.md#-963531066%2FFunctions%2F1324163850)(@NotNullp0: @NotNullFoldingDescriptor): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [preview](preview.md) | [main]<br>fun [preview](preview.md)(element: PsiElement, document: Document, quick: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)): [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)&gt; |
