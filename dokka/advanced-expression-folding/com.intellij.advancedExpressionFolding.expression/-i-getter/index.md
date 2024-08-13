//[advanced-expression-folding](../../../index.md)/[com.intellij.advancedExpressionFolding.expression](../index.md)/[IGetter](index.md)

# IGetter

interface [IGetter](index.md) : [INameable](../-i-nameable/index.md), [IFieldShift](../-i-field-shift/index.md)

#### Inheritors

| |
|---|
| [Getter](../-getter/index.md) |
| [GetterRecord](../../com.intellij.advancedExpressionFolding.expression.custom/-getter-record/index.md) |

## Functions

| Name | Summary |
|---|---|
| [buildFoldRegions](build-fold-regions.md) | [main]<br>abstract fun [buildFoldRegions](build-fold-regions.md)(@NotNullelement: @NotNullPsiElement, @NotNulldocument: @NotNullDocument, @Nullableparent: @Nullable[Expression](../-expression/index.md)): [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;FoldingDescriptor&gt; |
| [getGetterTextRange](get-getter-text-range.md) | [main]<br>@NotNull<br>abstract fun [getGetterTextRange](get-getter-text-range.md)(): @NotNullTextRange |
| [getName](get-name.md) | [main]<br>@NotNull<br>abstract fun [getName](get-name.md)(): @NotNull[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) |
| [getObject](get-object.md) | [main]<br>abstract fun [getObject](get-object.md)(): [Expression](../-expression/index.md) |
| [makeFieldShift](make-field-shift.md) | [main]<br>abstract fun [makeFieldShift](make-field-shift.md)() |
