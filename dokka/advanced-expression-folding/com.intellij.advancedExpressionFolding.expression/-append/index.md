//[advanced-expression-folding](../../../index.md)/[com.intellij.advancedExpressionFolding.expression](../index.md)/[Append](index.md)

# Append

[main]\
open class [Append](index.md) : [Operation](../-operation/index.md)

TODO: sb.append(interpolatedString).append(x) - merge x into interpolatedString TODO: merge multiple sb.append() into a single append(interpolatedString)

## Constructors

| | |
|---|---|
| [Append](-append.md) | [main]<br>constructor(@NotNullelement: @NotNullPsiElement, @NotNulltextRange: @NotNullTextRange, @NotNulloperands: @NotNull[List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)&lt;[Expression](../-expression/index.md)&gt;, assign: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)) |

## Properties

| Name | Summary |
|---|---|
| [EMPTY_ARRAY](../-expression/-e-m-p-t-y_-a-r-r-a-y.md) | [main]<br>val [EMPTY_ARRAY](../-expression/-e-m-p-t-y_-a-r-r-a-y.md): [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;FoldingDescriptor&gt; |
| [HIGHLIGHTED_GROUP_POSTFIX](../-expression/-h-i-g-h-l-i-g-h-t-e-d_-g-r-o-u-p_-p-o-s-t-f-i-x.md) | [main]<br>val [HIGHLIGHTED_GROUP_POSTFIX](../-expression/-h-i-g-h-l-i-g-h-t-e-d_-g-r-o-u-p_-p-o-s-t-f-i-x.md): [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) = &quot;:highlighting&quot; |
| [priority](../-operation/priority.md) | [main]<br>open val [priority](../-operation/priority.md): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |

## Functions

| Name | Summary |
|---|---|
| [buildFoldRegions](build-fold-regions.md) | [main]<br>open fun [buildFoldRegions](build-fold-regions.md)(@NotNullelement: @NotNullPsiElement, @NotNulldocument: @NotNullDocument, @Nullableparent: @Nullable[Expression](../-expression/index.md)): [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;FoldingDescriptor&gt;<br>open fun [buildFoldRegions](../-expression/build-fold-regions.md)(@NotNullelement: @NotNullPsiElement, @NotNulldocument: @NotNullDocument, @Nullableparent: @Nullable[Expression](../-expression/index.md), @NullableoverflowGroup: @NullableFoldingGroup, @NullableoverflowLeftPlaceholder: @Nullable[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html), @NullableoverflowRightPlaceholder: @Nullable[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)): [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;FoldingDescriptor&gt; |
| [equals](../-operation/equals.md) | [main]<br>open fun [equals](../-operation/equals.md)(o: [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [getCharacter](../-operation/get-character.md) | [main]<br>@NotNull<br>open fun [getCharacter](../-operation/get-character.md)(): @NotNull[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) |
| [getElement](../-expression/get-element.md) | [main]<br>@NotNull<br>open fun [getElement](../-expression/get-element.md)(): @NotNullPsiElement |
| [getHighlightedTextRange](../-expression/get-highlighted-text-range.md) | [main]<br>open fun [getHighlightedTextRange](../-expression/get-highlighted-text-range.md)(): TextRange |
| [getOperands](../-operation/get-operands.md) | [main]<br>@NotNull<br>open fun [getOperands](../-operation/get-operands.md)(): @NotNull[List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)&lt;[Expression](../-expression/index.md)&gt; |
| [getTextRange](../-expression/get-text-range.md) | [main]<br>@NotNull<br>open fun [getTextRange](../-expression/get-text-range.md)(): @NotNullTextRange |
| [hashCode](../-operation/hash-code.md) | [main]<br>open fun [hashCode](../-operation/hash-code.md)(): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [isCollapsedByDefault](is-collapsed-by-default.md) | [main]<br>open fun [isCollapsedByDefault](is-collapsed-by-default.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isHighlighted](is-highlighted.md) | [main]<br>open fun [isHighlighted](is-highlighted.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isLeftOverflow](../-expression/is-left-overflow.md) | [main]<br>open fun [isLeftOverflow](../-expression/is-left-overflow.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isNested](../-expression/is-nested.md) | [main]<br>open fun [isNested](../-expression/is-nested.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isOverflow](../-expression/is-overflow.md) | [main]<br>open fun [isOverflow](../-expression/is-overflow.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isRightOverflow](../-expression/is-right-overflow.md) | [main]<br>open fun [isRightOverflow](../-expression/is-right-overflow.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [supportsFoldRegions](supports-fold-regions.md) | [main]<br>open fun [supportsFoldRegions](supports-fold-regions.md)(@NotNulldocument: @NotNullDocument, @Nullableparent: @Nullable[Expression](../-expression/index.md)): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [toString](../-expression/to-string.md) | [main]<br>open fun [toString](../-expression/to-string.md)(): [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) |
