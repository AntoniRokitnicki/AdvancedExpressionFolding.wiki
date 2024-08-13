//[advanced-expression-folding](../../../index.md)/[com.intellij.advancedExpressionFolding.expression](../index.md)/[Expression](index.md)

# Expression

abstract class [Expression](index.md)

#### Inheritors

| |
|---|
| [ArrayStream](../-array-stream/index.md) |
| [TypeCast](../-type-cast/index.md) |
| [AbstractControlFlowCodeBlock](../-abstract-control-flow-code-block/index.md) |
| [Getter](../-getter/index.md) |
| [CharacterLiteral](../-character-literal/index.md) |
| [IfExpression](../-if-expression/index.md) |
| [Collect](../-collect/index.md) |
| [ForEachStatement](../-for-each-statement/index.md) |
| [NumberLiteral](../-number-literal/index.md) |
| [Operation](../-operation/index.md) |
| [SemicolonExpression](../-semicolon-expression/index.md) |
| [Setter](../-setter/index.md) |
| [ShortElvisExpression](../-short-elvis-expression/index.md) |
| [InterpolatedString](../-interpolated-string/index.md) |
| [ElvisExpression](../-elvis-expression/index.md) |
| [Variable](../-variable/index.md) |
| [ForEachIndexedStatement](../-for-each-indexed-statement/index.md) |
| [LocalDateLiteral](../-local-date-literal/index.md) |
| [Range](../-range/index.md) |
| [ArrayGet](../-array-get/index.md) |
| [StringLiteral](../-string-literal/index.md) |
| [Put](../-put/index.md) |
| [VariableDeclarationImpl](../-variable-declaration-impl/index.md) |
| [ListLiteral](../-list-literal/index.md) |
| [Function](../-function/index.md) |
| [Get](../-get/index.md) |
| [SyntheticExpressionImpl](../-synthetic-expression-impl/index.md) |
| [ArrayLiteral](../-array-literal/index.md) |
| [CompactControlFlowExpression](../-compact-control-flow-expression/index.md) |
| [StreamMapCallParam](../../com.intellij.advancedExpressionFolding.expression.stream/-stream-map-call-param/index.md) |
| [StreamExpression](../../com.intellij.advancedExpressionFolding.expression.stream/-stream-expression/index.md) |
| [StringExpression](../../com.intellij.advancedExpressionFolding.expression.stream/-string-expression/index.md) |
| [OptionalMapSafeCallParam](../../com.intellij.advancedExpressionFolding.expression.optional/-optional-map-safe-call-param/index.md) |
| [OptionalNotNullAssertionGet](../../com.intellij.advancedExpressionFolding.expression.optional/-optional-not-null-assertion-get/index.md) |
| [AbstractMultiExpression](../../com.intellij.advancedExpressionFolding.expression.custom/-abstract-multi-expression/index.md) |
| [AbstractSingleChildExpression](../../com.intellij.advancedExpressionFolding.expression.custom/-abstract-single-child-expression/index.md) |
| [BuilderShiftExpression](../../com.intellij.advancedExpressionFolding.expression.custom/-builder-shift-expression/index.md) |
| [ClassAnnotationExpression](../../com.intellij.advancedExpressionFolding.expression.custom/-class-annotation-expression/index.md) |
| [ElvisReturnNull](../../com.intellij.advancedExpressionFolding.expression.custom/-elvis-return-null/index.md) |
| [FieldConstExpression](../../com.intellij.advancedExpressionFolding.expression.custom/-field-const-expression/index.md) |
| [GetterRecord](../../com.intellij.advancedExpressionFolding.expression.custom/-getter-record/index.md) |
| [IfNullSafeExpression](../../com.intellij.advancedExpressionFolding.expression.custom/-if-null-safe-expression/index.md) |
| [LetReturnIt](../../com.intellij.advancedExpressionFolding.expression.custom/-let-return-it/index.md) |
| [NullAnnotationExpression](../../com.intellij.advancedExpressionFolding.expression.custom/-null-annotation-expression/index.md) |

## Constructors

| | |
|---|---|
| [Expression](-expression.md) | [main]<br>constructor(@NotNullelement: @NotNullPsiElement, @NotNulltextRange: @NotNullTextRange) |

## Properties

| Name | Summary |
|---|---|
| [EMPTY_ARRAY](-e-m-p-t-y_-a-r-r-a-y.md) | [main]<br>val [EMPTY_ARRAY](-e-m-p-t-y_-a-r-r-a-y.md): [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;FoldingDescriptor&gt; |
| [HIGHLIGHTED_GROUP_POSTFIX](-h-i-g-h-l-i-g-h-t-e-d_-g-r-o-u-p_-p-o-s-t-f-i-x.md) | [main]<br>val [HIGHLIGHTED_GROUP_POSTFIX](-h-i-g-h-l-i-g-h-t-e-d_-g-r-o-u-p_-p-o-s-t-f-i-x.md): [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) = &quot;:highlighting&quot; |

## Functions

| Name | Summary |
|---|---|
| [buildFoldRegions](build-fold-regions.md) | [main]<br>open fun [buildFoldRegions](build-fold-regions.md)(@NotNullelement: @NotNullPsiElement, @NotNulldocument: @NotNullDocument, @Nullableparent: @Nullable[Expression](index.md)): [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;FoldingDescriptor&gt;<br>open fun [buildFoldRegions](build-fold-regions.md)(@NotNullelement: @NotNullPsiElement, @NotNulldocument: @NotNullDocument, @Nullableparent: @Nullable[Expression](index.md), @NullableoverflowGroup: @NullableFoldingGroup, @NullableoverflowLeftPlaceholder: @Nullable[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html), @NullableoverflowRightPlaceholder: @Nullable[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)): [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;FoldingDescriptor&gt; |
| [equals](equals.md) | [main]<br>open fun [equals](equals.md)(o: [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [getElement](get-element.md) | [main]<br>@NotNull<br>open fun [getElement](get-element.md)(): @NotNullPsiElement |
| [getHighlightedTextRange](get-highlighted-text-range.md) | [main]<br>open fun [getHighlightedTextRange](get-highlighted-text-range.md)(): TextRange |
| [getTextRange](get-text-range.md) | [main]<br>@NotNull<br>open fun [getTextRange](get-text-range.md)(): @NotNullTextRange |
| [hashCode](hash-code.md) | [main]<br>open fun [hashCode](hash-code.md)(): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [isCollapsedByDefault](is-collapsed-by-default.md) | [main]<br>open fun [isCollapsedByDefault](is-collapsed-by-default.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isHighlighted](is-highlighted.md) | [main]<br>open fun [isHighlighted](is-highlighted.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isLeftOverflow](is-left-overflow.md) | [main]<br>open fun [isLeftOverflow](is-left-overflow.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isNested](is-nested.md) | [main]<br>open fun [isNested](is-nested.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isOverflow](is-overflow.md) | [main]<br>open fun [isOverflow](is-overflow.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isRightOverflow](is-right-overflow.md) | [main]<br>open fun [isRightOverflow](is-right-overflow.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [supportsFoldRegions](supports-fold-regions.md) | [main]<br>open fun [supportsFoldRegions](supports-fold-regions.md)(@NotNulldocument: @NotNullDocument, @Nullableparent: @Nullable[Expression](index.md)): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [toString](to-string.md) | [main]<br>open fun [toString](to-string.md)(): [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) |
