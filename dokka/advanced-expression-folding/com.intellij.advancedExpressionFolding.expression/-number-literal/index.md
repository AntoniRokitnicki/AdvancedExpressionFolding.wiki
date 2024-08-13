//[advanced-expression-folding](../../../index.md)/[com.intellij.advancedExpressionFolding.expression](../index.md)/[NumberLiteral](index.md)

# NumberLiteral

[main]\
open class [NumberLiteral](index.md) : [Expression](../-expression/index.md), [ArithmeticExpression](../-arithmetic-expression/index.md)

## Constructors

| | |
|---|---|
| [NumberLiteral](-number-literal.md) | [main]<br>constructor(@NotNullelement: @NotNullPsiElement, @NotNulltextRange: @NotNullTextRange, @NullablenumberTextRange: @NullableTextRange, @NotNullnumber: @NotNull[Number](https://docs.oracle.com/javase/8/docs/api/java/lang/Number.html), convert: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)) |

## Properties

| Name | Summary |
|---|---|
| [EMPTY_ARRAY](../-expression/-e-m-p-t-y_-a-r-r-a-y.md) | [main]<br>val [EMPTY_ARRAY](../-expression/-e-m-p-t-y_-a-r-r-a-y.md): [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;FoldingDescriptor&gt; |
| [HIGHLIGHTED_GROUP_POSTFIX](../-expression/-h-i-g-h-l-i-g-h-t-e-d_-g-r-o-u-p_-p-o-s-t-f-i-x.md) | [main]<br>val [HIGHLIGHTED_GROUP_POSTFIX](../-expression/-h-i-g-h-l-i-g-h-t-e-d_-g-r-o-u-p_-p-o-s-t-f-i-x.md): [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) = &quot;:highlighting&quot; |
| [number](number.md) | [main]<br>@NotNull<br>@get:NotNull<br>open val [number](number.md): @NotNull[Number](https://docs.oracle.com/javase/8/docs/api/java/lang/Number.html) |
| [numberTextRange](number-text-range.md) | [main]<br>@Nullable<br>@get:Nullable<br>open val [numberTextRange](number-text-range.md): @NullableTextRange |

## Functions

| Name | Summary |
|---|---|
| [buildFoldRegions](../-expression/build-fold-regions.md) | [main]<br>open fun [buildFoldRegions](../-expression/build-fold-regions.md)(@NotNullelement: @NotNullPsiElement, @NotNulldocument: @NotNullDocument, @Nullableparent: @Nullable[Expression](../-expression/index.md), @NullableoverflowGroup: @NullableFoldingGroup, @NullableoverflowLeftPlaceholder: @Nullable[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html), @NullableoverflowRightPlaceholder: @Nullable[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)): [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;FoldingDescriptor&gt;<br>open fun [buildFoldRegions](build-fold-regions.md)(@NotNullelement: @NotNullPsiElement, @NotNulldocument: @NotNullDocument, @Nullableparent: @Nullable[Expression](../-expression/index.md)): [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;FoldingDescriptor&gt; |
| [equals](equals.md) | [main]<br>open fun [equals](equals.md)(o: [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [getElement](../-expression/get-element.md) | [main]<br>@NotNull<br>open fun [getElement](../-expression/get-element.md)(): @NotNullPsiElement |
| [getHighlightedTextRange](../-expression/get-highlighted-text-range.md) | [main]<br>open fun [getHighlightedTextRange](../-expression/get-highlighted-text-range.md)(): TextRange |
| [getTextRange](../-expression/get-text-range.md) | [main]<br>@NotNull<br>open fun [getTextRange](../-expression/get-text-range.md)(): @NotNullTextRange |
| [hashCode](hash-code.md) | [main]<br>open fun [hashCode](hash-code.md)(): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [isCollapsedByDefault](../-expression/is-collapsed-by-default.md) | [main]<br>open fun [isCollapsedByDefault](../-expression/is-collapsed-by-default.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isHighlighted](is-highlighted.md) | [main]<br>open fun [isHighlighted](is-highlighted.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isLeftOverflow](../-expression/is-left-overflow.md) | [main]<br>open fun [isLeftOverflow](../-expression/is-left-overflow.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isNested](../-expression/is-nested.md) | [main]<br>open fun [isNested](../-expression/is-nested.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isOverflow](../-expression/is-overflow.md) | [main]<br>open fun [isOverflow](../-expression/is-overflow.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isRightOverflow](../-expression/is-right-overflow.md) | [main]<br>open fun [isRightOverflow](../-expression/is-right-overflow.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [supportsFoldRegions](supports-fold-regions.md) | [main]<br>open fun [supportsFoldRegions](supports-fold-regions.md)(@NotNulldocument: @NotNullDocument, @Nullableparent: @Nullable[Expression](../-expression/index.md)): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [toString](../-expression/to-string.md) | [main]<br>open fun [toString](../-expression/to-string.md)(): [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) |
