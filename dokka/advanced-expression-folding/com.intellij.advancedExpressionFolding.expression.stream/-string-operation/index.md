//[advanced-expression-folding](../../../index.md)/[com.intellij.advancedExpressionFolding.expression.stream](../index.md)/[StringOperation](index.md)

# StringOperation

[main]\
open class [StringOperation](index.md)(element: PsiElement, text: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), operands: [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[Expression](../../com.intellij.advancedExpressionFolding.expression/-expression/index.md)&gt; = emptyList(), textRange: TextRange = element.textRange) : [Operation](../../com.intellij.advancedExpressionFolding.expression/-operation/index.md)

## Constructors

| | |
|---|---|
| [StringOperation](-string-operation.md) | [main]<br>constructor(element: PsiElement, text: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), operands: [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[Expression](../../com.intellij.advancedExpressionFolding.expression/-expression/index.md)&gt; = emptyList(), textRange: TextRange = element.textRange) |

## Properties

| Name | Summary |
|---|---|
| [priority](../../com.intellij.advancedExpressionFolding.expression/-operation/priority.md) | [main]<br>val [priority](../../com.intellij.advancedExpressionFolding.expression/-operation/priority.md): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |

## Functions

| Name | Summary |
|---|---|
| [buildFoldRegions](../../com.intellij.advancedExpressionFolding.expression.custom/-wrapper-expression/index.md#-269170007%2FFunctions%2F1324163850) | [main]<br>open fun [buildFoldRegions](../../com.intellij.advancedExpressionFolding.expression.custom/-wrapper-expression/index.md#-269170007%2FFunctions%2F1324163850)(@NotNullelement: @NotNullPsiElement, @NotNulldocument: @NotNullDocument, @Nullableparent: @Nullable[Expression](../../com.intellij.advancedExpressionFolding.expression/-expression/index.md)?, @NullableoverflowGroup: @NullableFoldingGroup?, @NullableoverflowLeftPlaceholder: @Nullable[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)?, @NullableoverflowRightPlaceholder: @Nullable[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)?): [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;FoldingDescriptor&gt;<br>open override fun [buildFoldRegions](index.md#-736195343%2FFunctions%2F1324163850)(@NotNullelement: @NotNullPsiElement, @NotNulldocument: @NotNullDocument, @Nullableparent: @Nullable[Expression](../../com.intellij.advancedExpressionFolding.expression/-expression/index.md)?): [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;FoldingDescriptor&gt; |
| [equals](index.md#-151828430%2FFunctions%2F1324163850) | [main]<br>open operator override fun [equals](index.md#-151828430%2FFunctions%2F1324163850)(other: [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [getCharacter](../../com.intellij.advancedExpressionFolding.expression/-operation/get-character.md) | [main]<br>@NotNull<br>open fun [getCharacter](../../com.intellij.advancedExpressionFolding.expression/-operation/get-character.md)(): @NotNull[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| [getElement](../../com.intellij.advancedExpressionFolding.expression/-expression/get-element.md) | [main]<br>@NotNull<br>open fun [getElement](../../com.intellij.advancedExpressionFolding.expression/-expression/get-element.md)(): @NotNullPsiElement |
| [getHighlightedTextRange](../../com.intellij.advancedExpressionFolding.expression/-expression/get-highlighted-text-range.md) | [main]<br>open fun [getHighlightedTextRange](../../com.intellij.advancedExpressionFolding.expression/-expression/get-highlighted-text-range.md)(): TextRange |
| [getOperands](../../com.intellij.advancedExpressionFolding.expression/-operation/get-operands.md) | [main]<br>@NotNull<br>open fun [getOperands](../../com.intellij.advancedExpressionFolding.expression/-operation/get-operands.md)(): @NotNull[MutableList](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-mutable-list/index.html)&lt;[Expression](../../com.intellij.advancedExpressionFolding.expression/-expression/index.md)&gt; |
| [getTextRange](../../com.intellij.advancedExpressionFolding.expression/-expression/get-text-range.md) | [main]<br>@NotNull<br>open fun [getTextRange](../../com.intellij.advancedExpressionFolding.expression/-expression/get-text-range.md)(): @NotNullTextRange |
| [hashCode](../../com.intellij.advancedExpressionFolding.expression/-operation/hash-code.md) | [main]<br>open override fun [hashCode](../../com.intellij.advancedExpressionFolding.expression/-operation/hash-code.md)(): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [isCollapsedByDefault](is-collapsed-by-default.md) | [main]<br>open override fun [isCollapsedByDefault](is-collapsed-by-default.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isHighlighted](../../com.intellij.advancedExpressionFolding.expression/-expression/is-highlighted.md) | [main]<br>open fun [isHighlighted](../../com.intellij.advancedExpressionFolding.expression/-expression/is-highlighted.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isLeftOverflow](../../com.intellij.advancedExpressionFolding.expression/-expression/is-left-overflow.md) | [main]<br>open fun [isLeftOverflow](../../com.intellij.advancedExpressionFolding.expression/-expression/is-left-overflow.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isNested](../../com.intellij.advancedExpressionFolding.expression/-expression/is-nested.md) | [main]<br>open fun [isNested](../../com.intellij.advancedExpressionFolding.expression/-expression/is-nested.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isOverflow](../../com.intellij.advancedExpressionFolding.expression/-expression/is-overflow.md) | [main]<br>open fun [isOverflow](../../com.intellij.advancedExpressionFolding.expression/-expression/is-overflow.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isRightOverflow](../../com.intellij.advancedExpressionFolding.expression/-expression/is-right-overflow.md) | [main]<br>open fun [isRightOverflow](../../com.intellij.advancedExpressionFolding.expression/-expression/is-right-overflow.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [supportsFoldRegions](supports-fold-regions.md) | [main]<br>open override fun [supportsFoldRegions](supports-fold-regions.md)(document: Document, parent: [Expression](../../com.intellij.advancedExpressionFolding.expression/-expression/index.md)?): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [toString](../../com.intellij.advancedExpressionFolding.expression/-expression/to-string.md) | [main]<br>open override fun [toString](../../com.intellij.advancedExpressionFolding.expression/-expression/to-string.md)(): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
