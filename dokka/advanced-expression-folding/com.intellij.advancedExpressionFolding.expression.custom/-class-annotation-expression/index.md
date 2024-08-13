//[advanced-expression-folding](../../../index.md)/[com.intellij.advancedExpressionFolding.expression.custom](../index.md)/[ClassAnnotationExpression](index.md)

# ClassAnnotationExpression

open class [ClassAnnotationExpression](index.md)(element: PsiElement, customClassAnnotations: [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[CustomClassAnnotation](../-custom-class-annotation/index.md)&gt;, elementsToFold: [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;PsiElement?&gt;) : [Expression](../../com.intellij.advancedExpressionFolding.expression/-expression/index.md)

#### Inheritors

| |
|---|
| [FieldAnnotationExpression](../-field-annotation-expression/index.md) |

## Constructors

| | |
|---|---|
| [ClassAnnotationExpression](-class-annotation-expression.md) | [main]<br>constructor(element: PsiElement, customClassAnnotations: [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[CustomClassAnnotation](../-custom-class-annotation/index.md)&gt;, elementsToFold: [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;PsiElement?&gt;) |

## Functions

| Name | Summary |
|---|---|
| [buildFoldRegions](../-wrapper-expression/index.md#-269170007%2FFunctions%2F1324163850) | [main]<br>open fun [buildFoldRegions](../-wrapper-expression/index.md#-269170007%2FFunctions%2F1324163850)(@NotNullelement: @NotNullPsiElement, @NotNulldocument: @NotNullDocument, @Nullableparent: @Nullable[Expression](../../com.intellij.advancedExpressionFolding.expression/-expression/index.md)?, @NullableoverflowGroup: @NullableFoldingGroup?, @NullableoverflowLeftPlaceholder: @Nullable[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)?, @NullableoverflowRightPlaceholder: @Nullable[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)?): [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;FoldingDescriptor&gt;<br>open override fun [buildFoldRegions](build-fold-regions.md)(element: PsiElement, document: Document, parent: [Expression](../../com.intellij.advancedExpressionFolding.expression/-expression/index.md)?): [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;FoldingDescriptor&gt; |
| [equals](../-wrapper-expression/index.md#941600469%2FFunctions%2F1324163850) | [main]<br>open operator override fun [equals](../-wrapper-expression/index.md#941600469%2FFunctions%2F1324163850)(other: [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [getElement](../../com.intellij.advancedExpressionFolding.expression/-expression/get-element.md) | [main]<br>@NotNull<br>open fun [getElement](../../com.intellij.advancedExpressionFolding.expression/-expression/get-element.md)(): @NotNullPsiElement |
| [getHighlightedTextRange](../../com.intellij.advancedExpressionFolding.expression/-expression/get-highlighted-text-range.md) | [main]<br>open fun [getHighlightedTextRange](../../com.intellij.advancedExpressionFolding.expression/-expression/get-highlighted-text-range.md)(): TextRange |
| [getTextRange](../../com.intellij.advancedExpressionFolding.expression/-expression/get-text-range.md) | [main]<br>@NotNull<br>open fun [getTextRange](../../com.intellij.advancedExpressionFolding.expression/-expression/get-text-range.md)(): @NotNullTextRange |
| [hashCode](../../com.intellij.advancedExpressionFolding.expression/-expression/hash-code.md) | [main]<br>open override fun [hashCode](../../com.intellij.advancedExpressionFolding.expression/-expression/hash-code.md)(): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [isCollapsedByDefault](../../com.intellij.advancedExpressionFolding.expression/-expression/is-collapsed-by-default.md) | [main]<br>open fun [isCollapsedByDefault](../../com.intellij.advancedExpressionFolding.expression/-expression/is-collapsed-by-default.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isHighlighted](../../com.intellij.advancedExpressionFolding.expression/-expression/is-highlighted.md) | [main]<br>open fun [isHighlighted](../../com.intellij.advancedExpressionFolding.expression/-expression/is-highlighted.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isLeftOverflow](../../com.intellij.advancedExpressionFolding.expression/-expression/is-left-overflow.md) | [main]<br>open fun [isLeftOverflow](../../com.intellij.advancedExpressionFolding.expression/-expression/is-left-overflow.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isNested](is-nested.md) | [main]<br>open override fun [isNested](is-nested.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isOverflow](../../com.intellij.advancedExpressionFolding.expression/-expression/is-overflow.md) | [main]<br>open fun [isOverflow](../../com.intellij.advancedExpressionFolding.expression/-expression/is-overflow.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isRightOverflow](../../com.intellij.advancedExpressionFolding.expression/-expression/is-right-overflow.md) | [main]<br>open fun [isRightOverflow](../../com.intellij.advancedExpressionFolding.expression/-expression/is-right-overflow.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [supportsFoldRegions](supports-fold-regions.md) | [main]<br>open override fun [supportsFoldRegions](supports-fold-regions.md)(document: Document, parent: [Expression](../../com.intellij.advancedExpressionFolding.expression/-expression/index.md)?): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [toString](../../com.intellij.advancedExpressionFolding.expression/-expression/to-string.md) | [main]<br>open override fun [toString](../../com.intellij.advancedExpressionFolding.expression/-expression/to-string.md)(): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
