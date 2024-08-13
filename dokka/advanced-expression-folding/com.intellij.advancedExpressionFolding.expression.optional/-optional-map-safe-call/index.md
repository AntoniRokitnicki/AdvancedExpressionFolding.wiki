//[advanced-expression-folding](../../../index.md)/[com.intellij.advancedExpressionFolding.expression.optional](../index.md)/[OptionalMapSafeCall](index.md)

# OptionalMapSafeCall

[main]\
open class [OptionalMapSafeCall](index.md) : [Operation](../../com.intellij.advancedExpressionFolding.expression/-operation/index.md)

## Constructors

| | |
|---|---|
| [OptionalMapSafeCall](-optional-map-safe-call.md) | [main]<br>constructor(@NotNullelement: @NotNullPsiElement, @NotNulltextRange: @NotNullTextRange, @NotNulloperands: @NotNull[List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)&lt;[Expression](../../com.intellij.advancedExpressionFolding.expression/-expression/index.md)&gt;, flatMap: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)) |

## Properties

| Name | Summary |
|---|---|
| [EMPTY_ARRAY](../../com.intellij.advancedExpressionFolding.expression/-expression/-e-m-p-t-y_-a-r-r-a-y.md) | [main]<br>val [EMPTY_ARRAY](../../com.intellij.advancedExpressionFolding.expression/-expression/-e-m-p-t-y_-a-r-r-a-y.md): [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;FoldingDescriptor&gt; |
| [HIGHLIGHTED_GROUP_POSTFIX](../../com.intellij.advancedExpressionFolding.expression/-expression/-h-i-g-h-l-i-g-h-t-e-d_-g-r-o-u-p_-p-o-s-t-f-i-x.md) | [main]<br>val [HIGHLIGHTED_GROUP_POSTFIX](../../com.intellij.advancedExpressionFolding.expression/-expression/-h-i-g-h-l-i-g-h-t-e-d_-g-r-o-u-p_-p-o-s-t-f-i-x.md): [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) = &quot;:highlighting&quot; |
| [priority](../../com.intellij.advancedExpressionFolding.expression/-operation/priority.md) | [main]<br>open val [priority](../../com.intellij.advancedExpressionFolding.expression/-operation/priority.md): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |

## Functions

| Name | Summary |
|---|---|
| [buildFoldRegions](../../com.intellij.advancedExpressionFolding.expression/-expression/build-fold-regions.md) | [main]<br>open fun [buildFoldRegions](../../com.intellij.advancedExpressionFolding.expression/-expression/build-fold-regions.md)(@NotNullelement: @NotNullPsiElement, @NotNulldocument: @NotNullDocument, @Nullableparent: @Nullable[Expression](../../com.intellij.advancedExpressionFolding.expression/-expression/index.md), @NullableoverflowGroup: @NullableFoldingGroup, @NullableoverflowLeftPlaceholder: @Nullable[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html), @NullableoverflowRightPlaceholder: @Nullable[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)): [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;FoldingDescriptor&gt;<br>open fun [buildFoldRegions](../../com.intellij.advancedExpressionFolding.expression/-operation/build-fold-regions.md)(@NotNullelement: @NotNullPsiElement, @NotNulldocument: @NotNullDocument, @Nullableparent: @Nullable[Expression](../../com.intellij.advancedExpressionFolding.expression/-expression/index.md)): [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;FoldingDescriptor&gt; |
| [equals](../../com.intellij.advancedExpressionFolding.expression/-operation/equals.md) | [main]<br>open fun [equals](../../com.intellij.advancedExpressionFolding.expression/-operation/equals.md)(o: [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [getCharacter](../../com.intellij.advancedExpressionFolding.expression/-operation/get-character.md) | [main]<br>@NotNull<br>open fun [getCharacter](../../com.intellij.advancedExpressionFolding.expression/-operation/get-character.md)(): @NotNull[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) |
| [getElement](../../com.intellij.advancedExpressionFolding.expression/-expression/get-element.md) | [main]<br>@NotNull<br>open fun [getElement](../../com.intellij.advancedExpressionFolding.expression/-expression/get-element.md)(): @NotNullPsiElement |
| [getHighlightedTextRange](../../com.intellij.advancedExpressionFolding.expression/-expression/get-highlighted-text-range.md) | [main]<br>open fun [getHighlightedTextRange](../../com.intellij.advancedExpressionFolding.expression/-expression/get-highlighted-text-range.md)(): TextRange |
| [getOperands](../../com.intellij.advancedExpressionFolding.expression/-operation/get-operands.md) | [main]<br>@NotNull<br>open fun [getOperands](../../com.intellij.advancedExpressionFolding.expression/-operation/get-operands.md)(): @NotNull[List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)&lt;[Expression](../../com.intellij.advancedExpressionFolding.expression/-expression/index.md)&gt; |
| [getTextRange](../../com.intellij.advancedExpressionFolding.expression/-expression/get-text-range.md) | [main]<br>@NotNull<br>open fun [getTextRange](../../com.intellij.advancedExpressionFolding.expression/-expression/get-text-range.md)(): @NotNullTextRange |
| [hashCode](../../com.intellij.advancedExpressionFolding.expression/-operation/hash-code.md) | [main]<br>open fun [hashCode](../../com.intellij.advancedExpressionFolding.expression/-operation/hash-code.md)(): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [isCollapsedByDefault](is-collapsed-by-default.md) | [main]<br>open fun [isCollapsedByDefault](is-collapsed-by-default.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isHighlighted](../../com.intellij.advancedExpressionFolding.expression/-expression/is-highlighted.md) | [main]<br>open fun [isHighlighted](../../com.intellij.advancedExpressionFolding.expression/-expression/is-highlighted.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isLeftOverflow](../../com.intellij.advancedExpressionFolding.expression/-expression/is-left-overflow.md) | [main]<br>open fun [isLeftOverflow](../../com.intellij.advancedExpressionFolding.expression/-expression/is-left-overflow.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isNested](../../com.intellij.advancedExpressionFolding.expression/-expression/is-nested.md) | [main]<br>open fun [isNested](../../com.intellij.advancedExpressionFolding.expression/-expression/is-nested.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isOverflow](../../com.intellij.advancedExpressionFolding.expression/-expression/is-overflow.md) | [main]<br>open fun [isOverflow](../../com.intellij.advancedExpressionFolding.expression/-expression/is-overflow.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isRightOverflow](../../com.intellij.advancedExpressionFolding.expression/-expression/is-right-overflow.md) | [main]<br>open fun [isRightOverflow](../../com.intellij.advancedExpressionFolding.expression/-expression/is-right-overflow.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [supportsFoldRegions](supports-fold-regions.md) | [main]<br>open fun [supportsFoldRegions](supports-fold-regions.md)(@NotNulldocument: @NotNullDocument, @Nullableparent: @Nullable[Expression](../../com.intellij.advancedExpressionFolding.expression/-expression/index.md)): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [toString](../../com.intellij.advancedExpressionFolding.expression/-expression/to-string.md) | [main]<br>open fun [toString](../../com.intellij.advancedExpressionFolding.expression/-expression/to-string.md)(): [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) |
