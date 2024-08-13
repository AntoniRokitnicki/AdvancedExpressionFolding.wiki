//[advanced-expression-folding](../../../index.md)/[com.intellij.advancedExpressionFolding](../index.md)/[AbstractExpressionFoldingOptionsProvider](index.md)

# AbstractExpressionFoldingOptionsProvider

abstract class [AbstractExpressionFoldingOptionsProvider](index.md) : BeanConfigurable&lt;[AdvancedExpressionFoldingSettings.State](../-advanced-expression-folding-settings/-state/index.md)?&gt; , CodeFoldingOptionsProvider

#### Inheritors

| |
|---|
| [AdvancedExpressionFoldingOptionsProvider](../-advanced-expression-folding-options-provider/index.md) |

## Constructors

| | |
|---|---|
| [AbstractExpressionFoldingOptionsProvider](-abstract-expression-folding-options-provider.md) | [main]<br>constructor() |

## Functions

| Name | Summary |
|---|---|
| [apply](index.md#-1170588740%2FFunctions%2F1324163850) | [main]<br>open override fun [apply](index.md#-1170588740%2FFunctions%2F1324163850)() |
| [cancel](../-advanced-expression-folding-options-provider/index.md#1867776116%2FFunctions%2F1324163850) | [main]<br>open fun [cancel](../-advanced-expression-folding-options-provider/index.md#1867776116%2FFunctions%2F1324163850)() |
| [createComponent](create-component.md) | [main]<br>open override fun [createComponent](create-component.md)(): [JComponent](https://docs.oracle.com/javase/8/docs/api/javax/swing/JComponent.html)? |
| [disposeUIResources](../-advanced-expression-folding-options-provider/index.md#-393668100%2FFunctions%2F1324163850) | [main]<br>open fun [disposeUIResources](../-advanced-expression-folding-options-provider/index.md#-393668100%2FFunctions%2F1324163850)() |
| [getOptionDescriptors](../-advanced-expression-folding-options-provider/index.md#727507096%2FFunctions%2F1324163850) | [main]<br>@NotNull<br>open override fun [getOptionDescriptors](../-advanced-expression-folding-options-provider/index.md#727507096%2FFunctions%2F1324163850)(@NotNullp0: @NotNull[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), @NotNullp1: @NotNull[Function](https://docs.oracle.com/javase/8/docs/api/java/util/function/Function.html)&lt;in [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), @Nls[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)&gt;): @NotNull[MutableList](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-mutable-list/index.html)&lt;OptionDescription&gt; |
| [getPreferredFocusedComponent](../-advanced-expression-folding-options-provider/index.md#1030958301%2FFunctions%2F1324163850) | [main]<br>@Nullable<br>open fun [getPreferredFocusedComponent](../-advanced-expression-folding-options-provider/index.md#1030958301%2FFunctions%2F1324163850)(): @Nullable[JComponent](https://docs.oracle.com/javase/8/docs/api/javax/swing/JComponent.html)? |
| [getTitle](../-advanced-expression-folding-options-provider/index.md#-1436141938%2FFunctions%2F1324163850) | [main]<br>@Nullable<br>open fun [getTitle](../-advanced-expression-folding-options-provider/index.md#-1436141938%2FFunctions%2F1324163850)(): @Nullable[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)? |
| [isModified](../-advanced-expression-folding-options-provider/index.md#-922638979%2FFunctions%2F1324163850) | [main]<br>open override fun [isModified](../-advanced-expression-folding-options-provider/index.md#-922638979%2FFunctions%2F1324163850)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [reset](../-advanced-expression-folding-options-provider/index.md#926929147%2FFunctions%2F1324163850) | [main]<br>open override fun [reset](../-advanced-expression-folding-options-provider/index.md#926929147%2FFunctions%2F1324163850)() |
