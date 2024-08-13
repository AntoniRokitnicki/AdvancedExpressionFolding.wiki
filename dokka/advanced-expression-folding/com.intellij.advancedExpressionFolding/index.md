//[advanced-expression-folding](../../index.md)/[com.intellij.advancedExpressionFolding](index.md)

# Package-level declarations

## Types

| Name | Summary |
|---|---|
| [AbstractExpressionFoldingOptionsProvider](-abstract-expression-folding-options-provider/index.md) | [main]<br>abstract class [AbstractExpressionFoldingOptionsProvider](-abstract-expression-folding-options-provider/index.md) : BeanConfigurable&lt;[AdvancedExpressionFoldingSettings.State](-advanced-expression-folding-settings/-state/index.md)?&gt; , CodeFoldingOptionsProvider |
| [AdvancedExpressionFoldingBuilder](-advanced-expression-folding-builder/index.md) | [main]<br>class [AdvancedExpressionFoldingBuilder](-advanced-expression-folding-builder/index.md)(config: [AdvancedExpressionFoldingSettings.IConfig](-advanced-expression-folding-settings/-i-config/index.md) = getInstance().state) : FoldingBuilderEx, [AdvancedExpressionFoldingSettings.IConfig](-advanced-expression-folding-settings/-i-config/index.md) |
| [AdvancedExpressionFoldingOptionsProvider](-advanced-expression-folding-options-provider/index.md) | [main]<br>class [AdvancedExpressionFoldingOptionsProvider](-advanced-expression-folding-options-provider/index.md) : [AbstractExpressionFoldingOptionsProvider](-abstract-expression-folding-options-provider/index.md) |
| [AdvancedExpressionFoldingSettings](-advanced-expression-folding-settings/index.md) | [main]<br>class [AdvancedExpressionFoldingSettings](-advanced-expression-folding-settings/index.md) : PersistentStateComponent&lt;[AdvancedExpressionFoldingSettings.State](-advanced-expression-folding-settings/-state/index.md)&gt; |
| [BaseTest](-base-test/index.md) | [test]<br>abstract class [BaseTest](-base-test/index.md) : LightJavaCodeInsightFixtureTestCase5 |
| [CrazyFoldingTest](-crazy-folding-test/index.md) | [test]<br>@EnabledIfEnvironmentVariable(named = &quot;dev-mode&quot;, matches = &quot;1&quot;)<br>class [CrazyFoldingTest](-crazy-folding-test/index.md) : [BaseTest](-base-test/index.md) |
| [Description](-description/index.md) | [main]<br>typealias [Description](-description/index.md) = [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| [EmptyStorage](-empty-storage/index.md) | [main]<br>open class [EmptyStorage](-empty-storage/index.md) |
| [ExampleFile](-example-file/index.md) | [main]<br>typealias [ExampleFile](-example-file/index.md) = [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| [FoldingDataStorage](-folding-data-storage/index.md) | [test]<br>class [FoldingDataStorage](-folding-data-storage/index.md) : EmptyStorage |
| [FoldingEditorCreatedListener](-folding-editor-created-listener/index.md) | [main]<br>class [FoldingEditorCreatedListener](-folding-editor-created-listener/index.md) : EditorFactoryListener |
| [FoldingOffAction](-folding-off-action/index.md) | [main]<br>class [FoldingOffAction](-folding-off-action/index.md) : AnAction |
| [FoldingOnAction](-folding-on-action/index.md) | [main]<br>class [FoldingOnAction](-folding-on-action/index.md)(state: [AdvancedExpressionFoldingSettings.IConfig](-advanced-expression-folding-settings/-i-config/index.md) = AdvancedExpressionFoldingSettings.getInstance().state) : AnAction, [AdvancedExpressionFoldingSettings.IConfig](-advanced-expression-folding-settings/-i-config/index.md) |
| [FoldingService](-folding-service/index.md) | [main]<br>class [FoldingService](-folding-service/index.md) |
| [FoldingStartupActivity](-folding-startup-activity/index.md) | [main]<br>class [FoldingStartupActivity](-folding-startup-activity/index.md) : ProjectActivity |
| [FoldingTemporaryTestEditor](-folding-temporary-test-editor/index.md) | [test]<br>object [FoldingTemporaryTestEditor](-folding-temporary-test-editor/index.md) |
| [FoldingTest](-folding-test/index.md) | [test]<br>open class [FoldingTest](-folding-test/index.md) : [BaseTest](-base-test/index.md) |
| [FullFoldingTest](-full-folding-test/index.md) | [test]<br>class [FullFoldingTest](-full-folding-test/index.md) : [FoldingTest](-folding-test/index.md) |
| [GitUtils](-git-utils/index.md) | [test]<br>object [GitUtils](-git-utils/index.md) |
| [GlobalToggleFoldingAction](-global-toggle-folding-action/index.md) | [main]<br>class [GlobalToggleFoldingAction](-global-toggle-folding-action/index.md)(state: [AdvancedExpressionFoldingSettings.IConfig](-advanced-expression-folding-settings/-i-config/index.md) = AdvancedExpressionFoldingSettings.getInstance().state) : ToggleAction, [AdvancedExpressionFoldingSettings.IConfig](-advanced-expression-folding-settings/-i-config/index.md) |
| [PropertyUtilTest](-property-util-test/index.md) | [test]<br>class [PropertyUtilTest](-property-util-test/index.md) |
| [TestDynamicDataProvider](-test-dynamic-data-provider/index.md) | [test]<br>open class [TestDynamicDataProvider](-test-dynamic-data-provider/index.md) : IDynamicDataProvider |
| [UrlSuffix](-url-suffix/index.md) | [main]<br>typealias [UrlSuffix](-url-suffix/index.md) = [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |

## Properties

| Name | Summary |
|---|---|
| [store](store.md) | [main]<br>var [store](store.md): [EmptyStorage](-empty-storage/index.md) |
