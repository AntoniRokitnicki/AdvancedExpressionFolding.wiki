//[advanced-expression-folding](../../../index.md)/[com.intellij.advancedExpressionFolding](../index.md)/[GlobalToggleFoldingAction](index.md)

# GlobalToggleFoldingAction

[main]\
class [GlobalToggleFoldingAction](index.md)(state: [AdvancedExpressionFoldingSettings.IConfig](../-advanced-expression-folding-settings/-i-config/index.md) = AdvancedExpressionFoldingSettings.getInstance().state) : ToggleAction, [AdvancedExpressionFoldingSettings.IConfig](../-advanced-expression-folding-settings/-i-config/index.md)

## Constructors

| | |
|---|---|
| [GlobalToggleFoldingAction](-global-toggle-folding-action.md) | [main]<br>constructor(state: [AdvancedExpressionFoldingSettings.IConfig](../-advanced-expression-folding-settings/-i-config/index.md) = AdvancedExpressionFoldingSettings.getInstance().state) |

## Properties

| Name | Summary |
|---|---|
| [globalOn](../-advanced-expression-folding-settings/-i-config/global-on.md) | [main]<br>open override var [globalOn](../-advanced-expression-folding-settings/-i-config/global-on.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [memoryImprovement](../-advanced-expression-folding-settings/-i-config/memory-improvement.md) | [main]<br>open override val [memoryImprovement](../-advanced-expression-folding-settings/-i-config/memory-improvement.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [testDataFoldingDiff](../-advanced-expression-folding-settings/-i-config/test-data-folding-diff.md) | [main]<br>open override val [testDataFoldingDiff](../-advanced-expression-folding-settings/-i-config/test-data-folding-diff.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |

## Functions

| Name | Summary |
|---|---|
| [actionPerformed](index.md#-1370897290%2FFunctions%2F1324163850) | [main]<br>open override fun [actionPerformed](index.md#-1370897290%2FFunctions%2F1324163850)(@NotNullp0: @NotNullAnActionEvent) |
| [addSynonym](index.md#529199201%2FFunctions%2F1324163850) | [main]<br>open fun [addSynonym](index.md#529199201%2FFunctions%2F1324163850)(@NotNullp0: @NotNull[Supplier](https://docs.oracle.com/javase/8/docs/api/java/util/function/Supplier.html)&lt;@Nls[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)&gt;) |
| [addTextOverride](index.md#1305639728%2FFunctions%2F1324163850) | [main]<br>open fun [addTextOverride](index.md#1305639728%2FFunctions%2F1324163850)(@NotNullp0: @NotNull[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), @NotNullp1: @NotNull[Supplier](https://docs.oracle.com/javase/8/docs/api/java/util/function/Supplier.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)&gt;)<br>open fun [addTextOverride](index.md#-1452564100%2FFunctions%2F1324163850)(@NotNullp0: @NotNull[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), @NotNullp1: @NotNull[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)) |
| [applyTextOverride](index.md#690124428%2FFunctions%2F1324163850) | [main]<br>@ApiStatus.Internal<br>open fun [applyTextOverride](index.md#690124428%2FFunctions%2F1324163850)(@NotNullp0: @NotNullAnActionEvent)<br>@ApiStatus.Internal<br>open fun [applyTextOverride](index.md#1974118464%2FFunctions%2F1324163850)(@NotNullp0: @NotNull[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), @NotNullp1: @NotNullPresentation) |
| [beforeActionPerformedUpdate](index.md#1941038265%2FFunctions%2F1324163850) | [main]<br>open fun [beforeActionPerformedUpdate](index.md#1941038265%2FFunctions%2F1324163850)(@NotNullp0: @NotNullAnActionEvent) |
| [copyActionTextOverride](index.md#360692063%2FFunctions%2F1324163850) | [main]<br>@ApiStatus.Internal<br>open fun [copyActionTextOverride](index.md#360692063%2FFunctions%2F1324163850)(@NotNullp0: @NotNull[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), @NotNullp1: @NotNull[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), p2: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)) |
| [copyFrom](index.md#15745808%2FFunctions%2F1324163850) | [main]<br>fun [copyFrom](index.md#15745808%2FFunctions%2F1324163850)(@NotNullp0: @NotNullAnAction) |
| [copyShortcutFrom](index.md#916816618%2FFunctions%2F1324163850) | [main]<br>fun [copyShortcutFrom](index.md#916816618%2FFunctions%2F1324163850)(@NotNullp0: @NotNullAnAction) |
| [displayTextInToolbar](index.md#-1806124564%2FFunctions%2F1324163850) | [main]<br>open fun [displayTextInToolbar](index.md#-1806124564%2FFunctions%2F1324163850)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [getActionUpdateThread](get-action-update-thread.md) | [main]<br>open override fun [getActionUpdateThread](get-action-update-thread.md)(): ActionUpdateThread |
| [getShortcutSet](index.md#759683213%2FFunctions%2F1324163850) | [main]<br>@NotNull<br>fun [getShortcutSet](index.md#759683213%2FFunctions%2F1324163850)(): @NotNullShortcutSet |
| [getSynonyms](index.md#395000537%2FFunctions%2F1324163850) | [main]<br>@NotNull<br>open fun [getSynonyms](index.md#395000537%2FFunctions%2F1324163850)(): @NotNull[MutableList](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-mutable-list/index.html)&lt;[Supplier](https://docs.oracle.com/javase/8/docs/api/java/util/function/Supplier.html)&lt;@Nls[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)&gt;&gt; |
| [getTemplatePresentation](index.md#-410065027%2FFunctions%2F1324163850) | [main]<br>@NotNull<br>fun [getTemplatePresentation](index.md#-410065027%2FFunctions%2F1324163850)(): @NotNullPresentation |
| [getTemplateText](index.md#978306762%2FFunctions%2F1324163850) | [main]<br>@Nullable<br>open fun [getTemplateText](index.md#978306762%2FFunctions%2F1324163850)(): @Nullable[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)? |
| [isDefaultIcon](index.md#-1642892009%2FFunctions%2F1324163850) | [main]<br>open fun [isDefaultIcon](index.md#-1642892009%2FFunctions%2F1324163850)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isDumbAware](index.md#1229734425%2FFunctions%2F1324163850) | [main]<br>open override fun [isDumbAware](index.md#1229734425%2FFunctions%2F1324163850)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isEnabledInModalContext](index.md#1941658761%2FFunctions%2F1324163850) | [main]<br>fun [isEnabledInModalContext](index.md#1941658761%2FFunctions%2F1324163850)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isInInjectedContext](index.md#345936567%2FFunctions%2F1324163850) | [main]<br>open fun [isInInjectedContext](index.md#345936567%2FFunctions%2F1324163850)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isSelected](is-selected.md) | [main]<br>open override fun [isSelected](is-selected.md)(e: AnActionEvent): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isTransparentUpdate](index.md#-716124458%2FFunctions%2F1324163850) | [main]<br>open fun [~~isTransparentUpdate~~](index.md#-716124458%2FFunctions%2F1324163850)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [registerCustomShortcutSet](index.md#-695182873%2FFunctions%2F1324163850) | [main]<br>fun [registerCustomShortcutSet](index.md#-695182873%2FFunctions%2F1324163850)(@NotNullp0: @NotNullShortcutSet, @Nullablep1: @Nullable[JComponent](https://docs.oracle.com/javase/8/docs/api/javax/swing/JComponent.html)?)<br>fun [registerCustomShortcutSet](index.md#-1982635735%2FFunctions%2F1324163850)(@Nullablep0: @Nullable[JComponent](https://docs.oracle.com/javase/8/docs/api/javax/swing/JComponent.html)?, @Nullablep1: @NullableDisposable?)<br>fun [registerCustomShortcutSet](index.md#-1434939551%2FFunctions%2F1324163850)(@NotNullp0: @NotNullShortcutSet, @Nullablep1: @Nullable[JComponent](https://docs.oracle.com/javase/8/docs/api/javax/swing/JComponent.html)?, @Nullablep2: @NullableDisposable?)<br>fun [registerCustomShortcutSet](index.md#-1677479169%2FFunctions%2F1324163850)(p0: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), p1: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), @Nullablep2: @Nullable[JComponent](https://docs.oracle.com/javase/8/docs/api/javax/swing/JComponent.html)?) |
| [setDefaultIcon](index.md#-1736471232%2FFunctions%2F1324163850) | [main]<br>open fun [setDefaultIcon](index.md#-1736471232%2FFunctions%2F1324163850)(p0: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)) |
| [setInjectedContext](index.md#-689642917%2FFunctions%2F1324163850) | [main]<br>open fun [setInjectedContext](index.md#-689642917%2FFunctions%2F1324163850)(p0: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)) |
| [setSelected](set-selected.md) | [main]<br>open override fun [setSelected](set-selected.md)(e: AnActionEvent, state: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)) |
| [setShortcutSet](index.md#1733663726%2FFunctions%2F1324163850) | [main]<br>@ApiStatus.Internal<br>open fun [setShortcutSet](index.md#1733663726%2FFunctions%2F1324163850)(@NotNullp0: @NotNullShortcutSet) |
| [startInTransaction](index.md#1661843580%2FFunctions%2F1324163850) | [main]<br>open fun [~~startInTransaction~~](index.md#1661843580%2FFunctions%2F1324163850)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [toString](index.md#1604275815%2FFunctions%2F1324163850) | [main]<br>@Nls<br>open override fun [toString](index.md#1604275815%2FFunctions%2F1324163850)(): @Nls[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| [unregisterCustomShortcutSet](index.md#890235741%2FFunctions%2F1324163850) | [main]<br>fun [unregisterCustomShortcutSet](index.md#890235741%2FFunctions%2F1324163850)(@NotNullp0: @NotNull[JComponent](https://docs.oracle.com/javase/8/docs/api/javax/swing/JComponent.html)) |
| [update](index.md#-644011653%2FFunctions%2F1324163850) | [main]<br>open override fun [update](index.md#-644011653%2FFunctions%2F1324163850)(@NotNullp0: @NotNullAnActionEvent) |
| [useSmallerFontForTextInToolbar](index.md#-1597879753%2FFunctions%2F1324163850) | [main]<br>open fun [useSmallerFontForTextInToolbar](index.md#-1597879753%2FFunctions%2F1324163850)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
