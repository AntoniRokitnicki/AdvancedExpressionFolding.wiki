//[advanced-expression-folding](../../../index.md)/[com.intellij.advancedExpressionFolding.expression](../index.md)/[Operation](index.md)

# Operation

abstract class [Operation](index.md) : [Expression](../-expression/index.md)

#### Inheritors

| |
|---|
| [Multiply](../-multiply/index.md) |
| [RemainderAssign](../-remainder-assign/index.md) |
| [ShiftLeft](../-shift-left/index.md) |
| [AddAssignForCollection](../-add-assign-for-collection/index.md) |
| [Less](../-less/index.md) |
| [Remainder](../-remainder/index.md) |
| [MultiplyAssign](../-multiply-assign/index.md) |
| [ShiftRight](../-shift-right/index.md) |
| [Add](../-add/index.md) |
| [ShiftRightAssign](../-shift-right-assign/index.md) |
| [Remove](../-remove/index.md) |
| [Append](../-append/index.md) |
| [RemoveAssignForCollection](../-remove-assign-for-collection/index.md) |
| [Subtract](../-subtract/index.md) |
| [And](../-and/index.md) |
| [NotEqual](../-not-equal/index.md) |
| [Greater](../-greater/index.md) |
| [ShiftLeftAssign](../-shift-left-assign/index.md) |
| [Xor](../-xor/index.md) |
| [GreaterEqual](../-greater-equal/index.md) |
| [Divide](../-divide/index.md) |
| [AddAllAssign](../-add-all-assign/index.md) |
| [SubtractAssign](../-subtract-assign/index.md) |
| [RemoveAllAssign](../-remove-all-assign/index.md) |
| [AddAssign](../-add-assign/index.md) |
| [DivideAssign](../-divide-assign/index.md) |
| [AndAssign](../-and-assign/index.md) |
| [LessEqual](../-less-equal/index.md) |
| [Equal](../-equal/index.md) |
| [Or](../-or/index.md) |
| [StreamFilterNotNull](../../com.intellij.advancedExpressionFolding.expression.stream/-stream-filter-not-null/index.md) |
| [StreamMapCall](../../com.intellij.advancedExpressionFolding.expression.stream/-stream-map-call/index.md) |
| [StringOperation](../../com.intellij.advancedExpressionFolding.expression.stream/-string-operation/index.md) |
| [FieldShiftMethod](../../com.intellij.advancedExpressionFolding.expression.optional/-field-shift-method/index.md) |
| [OptionalMapSafeCall](../../com.intellij.advancedExpressionFolding.expression.optional/-optional-map-safe-call/index.md) |
| [OptionalOfNullable](../../com.intellij.advancedExpressionFolding.expression.optional/-optional-of-nullable/index.md) |
| [OptionalMapCall](../../com.intellij.advancedExpressionFolding.expression.optional/-optional-map-call/index.md) |
| [OptionalOrElseElvis](../../com.intellij.advancedExpressionFolding.expression.optional/-optional-or-else-elvis/index.md) |

## Constructors

| | |
|---|---|
| [Operation](-operation.md) | [main]<br>constructor(@NotNullelement: @NotNullPsiElement, @NotNulltextRange: @NotNullTextRange, @NotNullcharacter: @NotNull[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html), priority: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), @NotNulloperands: @NotNull[List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)&lt;[Expression](../-expression/index.md)&gt;) |

## Properties

| Name | Summary |
|---|---|
| [EMPTY_ARRAY](../-expression/-e-m-p-t-y_-a-r-r-a-y.md) | [main]<br>val [EMPTY_ARRAY](../-expression/-e-m-p-t-y_-a-r-r-a-y.md): [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;FoldingDescriptor&gt; |
| [HIGHLIGHTED_GROUP_POSTFIX](../-expression/-h-i-g-h-l-i-g-h-t-e-d_-g-r-o-u-p_-p-o-s-t-f-i-x.md) | [main]<br>val [HIGHLIGHTED_GROUP_POSTFIX](../-expression/-h-i-g-h-l-i-g-h-t-e-d_-g-r-o-u-p_-p-o-s-t-f-i-x.md): [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) = &quot;:highlighting&quot; |
| [priority](priority.md) | [main]<br>open val [priority](priority.md): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |

## Functions

| Name | Summary |
|---|---|
| [buildFoldRegions](../-expression/build-fold-regions.md) | [main]<br>open fun [buildFoldRegions](../-expression/build-fold-regions.md)(@NotNullelement: @NotNullPsiElement, @NotNulldocument: @NotNullDocument, @Nullableparent: @Nullable[Expression](../-expression/index.md), @NullableoverflowGroup: @NullableFoldingGroup, @NullableoverflowLeftPlaceholder: @Nullable[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html), @NullableoverflowRightPlaceholder: @Nullable[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)): [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;FoldingDescriptor&gt;<br>open fun [buildFoldRegions](build-fold-regions.md)(@NotNullelement: @NotNullPsiElement, @NotNulldocument: @NotNullDocument, @Nullableparent: @Nullable[Expression](../-expression/index.md)): [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;FoldingDescriptor&gt; |
| [equals](equals.md) | [main]<br>open fun [equals](equals.md)(o: [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [getCharacter](get-character.md) | [main]<br>@NotNull<br>open fun [getCharacter](get-character.md)(): @NotNull[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) |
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
