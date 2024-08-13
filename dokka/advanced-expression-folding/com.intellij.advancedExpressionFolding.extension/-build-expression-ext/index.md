//[advanced-expression-folding](../../../index.md)/[com.intellij.advancedExpressionFolding.extension](../index.md)/[BuildExpressionExt](index.md)

# BuildExpressionExt

[main]\
open class [BuildExpressionExt](index.md)

## Constructors

| | |
|---|---|
| [BuildExpressionExt](-build-expression-ext.md) | [main]<br>constructor() |

## Functions

| Name | Summary |
|---|---|
| [collectFoldRegionsRecursively](collect-fold-regions-recursively.md) | [main]<br>@NotNull<br>open fun [collectFoldRegionsRecursively](collect-fold-regions-recursively.md)(@NotNullelement: @NotNullPsiElement, @NotNulldocument: @NotNullDocument, quick: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)): @NotNull[Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;@NotNullFoldingDescriptor&gt; |
| [getAnyExpression](get-any-expression.md) | [main]<br>@NotNull<br>open fun [getAnyExpression](get-any-expression.md)(@NotNullelement: @NotNullPsiElement, @Nullabledocument: @NullableDocument): @NotNull[Expression](../../com.intellij.advancedExpressionFolding.expression/-expression/index.md) |
| [getNonSyntheticExpression](get-non-synthetic-expression.md) | [main]<br>@Nullable<br>open fun [getNonSyntheticExpression](get-non-synthetic-expression.md)(@NotNullelement: @NotNullPsiElement, @Nullabledocument: @NullableDocument): @Nullable[Expression](../../com.intellij.advancedExpressionFolding.expression/-expression/index.md)<br>TODO: Think how we can prevent IndexNotReadyException (e.g. |
