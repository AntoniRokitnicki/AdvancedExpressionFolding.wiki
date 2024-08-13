//[advanced-expression-folding](../../../index.md)/[com.intellij.advancedExpressionFolding.expression](../index.md)/[Range](index.md)

# Range

open class [Range](index.md) : [Expression](../-expression/index.md)

#### Inheritors

| |
|---|
| [ForStatement](../-for-statement/index.md) |

## Constructors

| | |
|---|---|
| [Range](-range.md) | [main]<br>constructor(@NotNullelement: @NotNullPsiElement, @NotNulltextRange: @NotNullTextRange, @NotNulloperand: @NotNull[Expression](../-expression/index.md), @NotNullstartRange: @NotNull[Expression](../-expression/index.md), startInclusive: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html), @NotNullendRange: @NotNull[Expression](../-expression/index.md), endInclusive: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)) |

## Properties

| Name | Summary |
|---|---|
| [EMPTY_ARRAY](../-expression/-e-m-p-t-y_-a-r-r-a-y.md) | [main]<br>val [EMPTY_ARRAY](../-expression/-e-m-p-t-y_-a-r-r-a-y.md): [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;FoldingDescriptor&gt; |
| [HIGHLIGHTED_GROUP_POSTFIX](../-expression/-h-i-g-h-l-i-g-h-t-e-d_-g-r-o-u-p_-p-o-s-t-f-i-x.md) | [main]<br>val [HIGHLIGHTED_GROUP_POSTFIX](../-expression/-h-i-g-h-l-i-g-h-t-e-d_-g-r-o-u-p_-p-o-s-t-f-i-x.md): [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) = &quot;:highlighting&quot; |
| [operand](operand.md) | [main]<br>@NotNull<br>@get:NotNull<br>open val [operand](operand.md): @NotNull[Expression](../-expression/index.md) |
| [RANGE_COMMA_DELIMITER](-r-a-n-g-e_-c-o-m-m-a_-d-e-l-i-m-i-t-e-r.md) | [main]<br>val [RANGE_COMMA_DELIMITER](-r-a-n-g-e_-c-o-m-m-a_-d-e-l-i-m-i-t-e-r.md): [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) = &quot;, &quot; |
| [RANGE_IN_SEPARATOR](-r-a-n-g-e_-i-n_-s-e-p-a-r-a-t-o-r.md) | [main]<br>val [RANGE_IN_SEPARATOR](-r-a-n-g-e_-i-n_-s-e-p-a-r-a-t-o-r.md): [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) = &quot;in&quot; |

## Functions

| Name | Summary |
|---|---|
| [buildFoldRegions](../-expression/build-fold-regions.md) | [main]<br>open fun [buildFoldRegions](../-expression/build-fold-regions.md)(@NotNullelement: @NotNullPsiElement, @NotNulldocument: @NotNullDocument, @Nullableparent: @Nullable[Expression](../-expression/index.md), @NullableoverflowGroup: @NullableFoldingGroup, @NullableoverflowLeftPlaceholder: @Nullable[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html), @NullableoverflowRightPlaceholder: @Nullable[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)): [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;FoldingDescriptor&gt;<br>open fun [buildFoldRegions](build-fold-regions.md)(@NotNullelement: @NotNullPsiElement, @NotNulldocument: @NotNullDocument, @Nullableparent: @Nullable[Expression](../-expression/index.md)): [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;FoldingDescriptor&gt; |
| [equals](equals.md) | [main]<br>open fun [equals](equals.md)(o: [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [getElement](../-expression/get-element.md) | [main]<br>@NotNull<br>open fun [getElement](../-expression/get-element.md)(): @NotNullPsiElement |
| [getEnd](get-end.md) | [main]<br>@NotNull<br>open fun [getEnd](get-end.md)(): @NotNull[Expression](../-expression/index.md) |
| [getHighlightedTextRange](../-expression/get-highlighted-text-range.md) | [main]<br>open fun [getHighlightedTextRange](../-expression/get-highlighted-text-range.md)(): TextRange |
| [getStart](get-start.md) | [main]<br>@NotNull<br>open fun [getStart](get-start.md)(): @NotNull[Expression](../-expression/index.md) |
| [getTextRange](../-expression/get-text-range.md) | [main]<br>@NotNull<br>open fun [getTextRange](../-expression/get-text-range.md)(): @NotNullTextRange |
| [hashCode](hash-code.md) | [main]<br>open fun [hashCode](hash-code.md)(): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [isCollapsedByDefault](../-expression/is-collapsed-by-default.md) | [main]<br>open fun [isCollapsedByDefault](../-expression/is-collapsed-by-default.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isEndInclusive](is-end-inclusive.md) | [main]<br>open fun [isEndInclusive](is-end-inclusive.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isHighlighted](../-expression/is-highlighted.md) | [main]<br>open fun [isHighlighted](../-expression/is-highlighted.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isLeftOverflow](../-expression/is-left-overflow.md) | [main]<br>open fun [isLeftOverflow](../-expression/is-left-overflow.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isNested](../-expression/is-nested.md) | [main]<br>open fun [isNested](../-expression/is-nested.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isOverflow](../-expression/is-overflow.md) | [main]<br>open fun [isOverflow](../-expression/is-overflow.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isRightOverflow](../-expression/is-right-overflow.md) | [main]<br>open fun [isRightOverflow](../-expression/is-right-overflow.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isStartInclusive](is-start-inclusive.md) | [main]<br>open fun [isStartInclusive](is-start-inclusive.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [supportsFoldRegions](supports-fold-regions.md) | [main]<br>open fun [supportsFoldRegions](supports-fold-regions.md)(@NotNulldocument: @NotNullDocument, @Nullableparent: @Nullable[Expression](../-expression/index.md)): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [toString](../-expression/to-string.md) | [main]<br>open fun [toString](../-expression/to-string.md)(): [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) |
