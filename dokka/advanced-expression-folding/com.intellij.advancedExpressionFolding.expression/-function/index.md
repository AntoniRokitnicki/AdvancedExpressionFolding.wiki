//[advanced-expression-folding](../../../index.md)/[com.intellij.advancedExpressionFolding.expression](../index.md)/[Function](index.md)

# Function

abstract class [Function](index.md) : [Expression](../-expression/index.md)

#### Inheritors

| |
|---|
| [Asin](../-asin/index.md) |
| [Cosh](../-cosh/index.md) |
| [Atan](../-atan/index.md) |
| [Rint](../-rint/index.md) |
| [ToDegrees](../-to-degrees/index.md) |
| [Round](../-round/index.md) |
| [Cos](../-cos/index.md) |
| [Sqrt](../-sqrt/index.md) |
| [Pow](../-pow/index.md) |
| [Exp](../-exp/index.md) |
| [Gcd](../-gcd/index.md) |
| [Tanh](../-tanh/index.md) |
| [Cbrt](../-cbrt/index.md) |
| [ToRadians](../-to-radians/index.md) |
| [Signum](../-signum/index.md) |
| [Ceil](../-ceil/index.md) |
| [Random](../-random/index.md) |
| [Negate](../-negate/index.md) |
| [Sinh](../-sinh/index.md) |
| [Slice](../-slice/index.md) |
| [Max](../-max/index.md) |
| [Min](../-min/index.md) |
| [Abs](../-abs/index.md) |
| [Log](../-log/index.md) |
| [Ulp](../-ulp/index.md) |
| [Log10](../-log10/index.md) |
| [Not](../-not/index.md) |
| [SetLiteral](../-set-literal/index.md) |
| [Atan2](../-atan2/index.md) |
| [Acos](../-acos/index.md) |
| [Floor](../-floor/index.md) |
| [Tan](../-tan/index.md) |
| [Sin](../-sin/index.md) |

## Constructors

| | |
|---|---|
| [Function](-function.md) | [main]<br>constructor(@NotNullelement: @NotNullPsiElement, @NotNulltextRange: @NotNullTextRange, @NotNullname: @NotNull[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html), @NotNulloperands: @NotNull[List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)&lt;[Expression](../-expression/index.md)&gt;) |

## Properties

| Name | Summary |
|---|---|
| [EMPTY_ARRAY](../-expression/-e-m-p-t-y_-a-r-r-a-y.md) | [main]<br>val [EMPTY_ARRAY](../-expression/-e-m-p-t-y_-a-r-r-a-y.md): [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;FoldingDescriptor&gt; |
| [HIGHLIGHTED_GROUP_POSTFIX](../-expression/-h-i-g-h-l-i-g-h-t-e-d_-g-r-o-u-p_-p-o-s-t-f-i-x.md) | [main]<br>val [HIGHLIGHTED_GROUP_POSTFIX](../-expression/-h-i-g-h-l-i-g-h-t-e-d_-g-r-o-u-p_-p-o-s-t-f-i-x.md): [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) = &quot;:highlighting&quot; |

## Functions

| Name | Summary |
|---|---|
| [buildFoldRegions](../-expression/build-fold-regions.md) | [main]<br>open fun [buildFoldRegions](../-expression/build-fold-regions.md)(@NotNullelement: @NotNullPsiElement, @NotNulldocument: @NotNullDocument, @Nullableparent: @Nullable[Expression](../-expression/index.md), @NullableoverflowGroup: @NullableFoldingGroup, @NullableoverflowLeftPlaceholder: @Nullable[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html), @NullableoverflowRightPlaceholder: @Nullable[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)): [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;FoldingDescriptor&gt;<br>open fun [buildFoldRegions](build-fold-regions.md)(@NotNullelement: @NotNullPsiElement, @NotNulldocument: @NotNullDocument, @Nullableparent: @Nullable[Expression](../-expression/index.md)): [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;FoldingDescriptor&gt; |
| [equals](equals.md) | [main]<br>open fun [equals](equals.md)(o: [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [getElement](../-expression/get-element.md) | [main]<br>@NotNull<br>open fun [getElement](../-expression/get-element.md)(): @NotNullPsiElement |
| [getHighlightedTextRange](../-expression/get-highlighted-text-range.md) | [main]<br>open fun [getHighlightedTextRange](../-expression/get-highlighted-text-range.md)(): TextRange |
| [getOperands](get-operands.md) | [main]<br>@NotNull<br>open fun [getOperands](get-operands.md)(): @NotNull[List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)&lt;[Expression](../-expression/index.md)&gt; |
| [getTextRange](../-expression/get-text-range.md) | [main]<br>@NotNull<br>open fun [getTextRange](../-expression/get-text-range.md)(): @NotNullTextRange |
| [hashCode](hash-code.md) | [main]<br>open fun [hashCode](hash-code.md)(): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [isCollapsedByDefault](is-collapsed-by-default.md) | [main]<br>open fun [isCollapsedByDefault](is-collapsed-by-default.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isHighlighted](../-expression/is-highlighted.md) | [main]<br>open fun [isHighlighted](../-expression/is-highlighted.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isLeftOverflow](../-expression/is-left-overflow.md) | [main]<br>open fun [isLeftOverflow](../-expression/is-left-overflow.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isNested](../-expression/is-nested.md) | [main]<br>open fun [isNested](../-expression/is-nested.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isOverflow](../-expression/is-overflow.md) | [main]<br>open fun [isOverflow](../-expression/is-overflow.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isRightOverflow](../-expression/is-right-overflow.md) | [main]<br>open fun [isRightOverflow](../-expression/is-right-overflow.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [supportsFoldRegions](supports-fold-regions.md) | [main]<br>open fun [supportsFoldRegions](supports-fold-regions.md)(@NotNulldocument: @NotNullDocument, @Nullableparent: @Nullable[Expression](../-expression/index.md)): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [toString](../-expression/to-string.md) | [main]<br>open fun [toString](../-expression/to-string.md)(): [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) |
