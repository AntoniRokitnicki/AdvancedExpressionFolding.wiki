//[advanced-expression-folding](../../../index.md)/[com.intellij.advancedExpressionFolding.extension.methodcall.dynamic](../index.md)/[AddDynamicMethodFoldingIntention](index.md)

# AddDynamicMethodFoldingIntention

[main]\
class [AddDynamicMethodFoldingIntention](index.md) : IntentionAction

## Constructors

| | |
|---|---|
| [AddDynamicMethodFoldingIntention](-add-dynamic-method-folding-intention.md) | [main]<br>constructor() |

## Functions

| Name | Summary |
|---|---|
| [asIntention](index.md#-672520704%2FFunctions%2F1324163850) | [main]<br>@NotNull<br>open override fun [asIntention](index.md#-672520704%2FFunctions%2F1324163850)(): @NotNullIntentionAction |
| [asModCommandAction](index.md#-90620017%2FFunctions%2F1324163850) | [main]<br>@Nullable<br>open override fun [asModCommandAction](index.md#-90620017%2FFunctions%2F1324163850)(): @NullableModCommandAction? |
| [generatePreview](index.md#-400666783%2FFunctions%2F1324163850) | [main]<br>@NotNull<br>open fun [generatePreview](index.md#-400666783%2FFunctions%2F1324163850)(@NotNullp0: @NotNullProject, @NotNullp1: @NotNullEditor, @NotNullp2: @NotNullPsiFile): @NotNullIntentionPreviewInfo |
| [getElementToMakeWritable](index.md#1169644050%2FFunctions%2F1324163850) | [main]<br>@Nullable<br>open fun [getElementToMakeWritable](index.md#1169644050%2FFunctions%2F1324163850)(@NotNullp0: @NotNullPsiFile): @NullablePsiElement? |
| [getFamilyName](get-family-name.md) | [main]<br>open override fun [getFamilyName](get-family-name.md)(): @Nls(capitalization = Nls.Capitalization.Sentence)[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| [getFileModifierForPreview](index.md#1305083441%2FFunctions%2F1324163850) | [main]<br>@Nullable<br>open fun [getFileModifierForPreview](index.md#1305083441%2FFunctions%2F1324163850)(@NotNullp0: @NotNullPsiFile): @NullableFileModifier? |
| [getText](get-text.md) | [main]<br>open override fun [getText](get-text.md)(): @Nls(capitalization = Nls.Capitalization.Sentence)[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| [invoke](invoke.md) | [main]<br>open operator override fun [invoke](invoke.md)(project: Project, editor: Editor, file: PsiFile) |
| [isAvailable](is-available.md) | [main]<br>open override fun [isAvailable](is-available.md)(project: Project, editor: Editor, file: PsiFile): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [startInWriteAction](start-in-write-action.md) | [main]<br>open override fun [startInWriteAction](start-in-write-action.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
