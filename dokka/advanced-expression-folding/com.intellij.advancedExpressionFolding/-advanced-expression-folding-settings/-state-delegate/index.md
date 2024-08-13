//[advanced-expression-folding](../../../../index.md)/[com.intellij.advancedExpressionFolding](../../index.md)/[AdvancedExpressionFoldingSettings](../index.md)/[StateDelegate](index.md)

# StateDelegate

open class [StateDelegate](index.md)(state: [AdvancedExpressionFoldingSettings.State](../-state/index.md) = getInstance().state) : [AdvancedExpressionFoldingSettings.IState](../-i-state/index.md)

#### Inheritors

| |
|---|
| [BaseExtension](../../../com.intellij.advancedExpressionFolding.extension/-base-extension/index.md) |
| [CacheExt](../../../com.intellij.advancedExpressionFolding.extension/-cache-ext/index.md) |

## Constructors

| | |
|---|---|
| [StateDelegate](-state-delegate.md) | [main]<br>constructor(state: [AdvancedExpressionFoldingSettings.State](../-state/index.md) = getInstance().state) |

## Properties

| Name | Summary |
|---|---|
| [arithmeticExpressions](../-i-less-important-state/arithmetic-expressions.md) | [main]<br>open override val [arithmeticExpressions](../-i-less-important-state/arithmetic-expressions.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [assertsCollapse](../-i-state/asserts-collapse.md) | [main]<br>open override val [assertsCollapse](../-i-state/asserts-collapse.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [castExpressionsCollapse](../-i-state/cast-expressions-collapse.md) | [main]<br>open override val [castExpressionsCollapse](../-i-state/cast-expressions-collapse.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [checkExpressionsCollapse](../-i-state/check-expressions-collapse.md) | [main]<br>open override val [checkExpressionsCollapse](../-i-state/check-expressions-collapse.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [compactControlFlowSyntaxCollapse](../-i-state/compact-control-flow-syntax-collapse.md) | [main]<br>open override val [compactControlFlowSyntaxCollapse](../-i-state/compact-control-flow-syntax-collapse.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [comparingExpressionsCollapse](../-i-state/comparing-expressions-collapse.md) | [main]<br>open override val [comparingExpressionsCollapse](../-i-state/comparing-expressions-collapse.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [comparingLocalDatesCollapse](../-i-state/comparing-local-dates-collapse.md) | [main]<br>open override val [comparingLocalDatesCollapse](../-i-state/comparing-local-dates-collapse.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [concatenationExpressionsCollapse](../-i-state/concatenation-expressions-collapse.md) | [main]<br>open override val [concatenationExpressionsCollapse](../-i-state/concatenation-expressions-collapse.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [const](../-i-state/const.md) | [main]<br>open override val [const](../-i-state/const.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [controlFlowMultiStatementCodeBlockCollapse](../-i-less-important-state/control-flow-multi-statement-code-block-collapse.md) | [main]<br>open override val [controlFlowMultiStatementCodeBlockCollapse](../-i-less-important-state/control-flow-multi-statement-code-block-collapse.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [controlFlowSingleStatementCodeBlockCollapse](../-i-less-important-state/control-flow-single-statement-code-block-collapse.md) | [main]<br>open override val [controlFlowSingleStatementCodeBlockCollapse](../-i-less-important-state/control-flow-single-statement-code-block-collapse.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [destructuring](../-i-less-important-state/destructuring.md) | [main]<br>open override val [destructuring](../-i-less-important-state/destructuring.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [dynamic](../-i-less-important-state/dynamic.md) | [main]<br>open override val [dynamic](../-i-less-important-state/dynamic.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [emojify](../-i-less-important-state/emojify.md) | [main]<br>open override val [emojify](../-i-less-important-state/emojify.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [experimental](../-i-less-important-state/experimental.md) | [main]<br>open override var [experimental](../-i-less-important-state/experimental.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [expressionFunc](../-i-less-important-state/expression-func.md) | [main]<br>open override val [expressionFunc](../-i-less-important-state/expression-func.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [fieldShift](../-i-state/field-shift.md) | [main]<br>open override val [fieldShift](../-i-state/field-shift.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [fieldShiftOld](../-i-less-important-state/field-shift-old.md) | [main]<br>open override val [fieldShiftOld](../-i-less-important-state/field-shift-old.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [finalEmoji](../-i-less-important-state/final-emoji.md) | [main]<br>open override val [finalEmoji](../-i-less-important-state/final-emoji.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [finalRemoval](../-i-less-important-state/final-removal.md) | [main]<br>open override val [finalRemoval](../-i-less-important-state/final-removal.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [getExpressionsCollapse](../-i-state/get-expressions-collapse.md) | [main]<br>open override val [getExpressionsCollapse](../-i-state/get-expressions-collapse.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [getSetExpressionsCollapse](../-i-state/get-set-expressions-collapse.md) | [main]<br>open override val [getSetExpressionsCollapse](../-i-state/get-set-expressions-collapse.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [ifNullSafe](../-i-state/if-null-safe.md) | [main]<br>open override val [ifNullSafe](../-i-state/if-null-safe.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [interfaceExtensionProperties](../-i-less-important-state/interface-extension-properties.md) | [main]<br>open override val [interfaceExtensionProperties](../-i-less-important-state/interface-extension-properties.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [kotlinQuickReturn](../-i-state/kotlin-quick-return.md) | [main]<br>open override val [kotlinQuickReturn](../-i-state/kotlin-quick-return.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [localDateLiteralCollapse](../-i-less-important-state/local-date-literal-collapse.md) | [main]<br>open override val [localDateLiteralCollapse](../-i-less-important-state/local-date-literal-collapse.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [localDateLiteralPostfixCollapse](../-i-less-important-state/local-date-literal-postfix-collapse.md) | [main]<br>open override val [localDateLiteralPostfixCollapse](../-i-less-important-state/local-date-literal-postfix-collapse.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [logFolding](../-i-state/log-folding.md) | [main]<br>open override val [logFolding](../-i-state/log-folding.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [lombok](../-i-state/lombok.md) | [main]<br>open override val [lombok](../-i-state/lombok.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [lombokDirtyOff](../-i-less-important-state/lombok-dirty-off.md) | [main]<br>open override val [lombokDirtyOff](../-i-less-important-state/lombok-dirty-off.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [nullable](../-i-state/nullable.md) | [main]<br>open override val [nullable](../-i-state/nullable.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [optional](../-i-state/optional.md) | [main]<br>open override val [optional](../-i-state/optional.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [println](../-i-state/println.md) | [main]<br>open override val [println](../-i-state/println.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [rangeExpressionsCollapse](../-i-state/range-expressions-collapse.md) | [main]<br>open override val [rangeExpressionsCollapse](../-i-state/range-expressions-collapse.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [semicolonsCollapse](../-i-less-important-state/semicolons-collapse.md) | [main]<br>open override val [semicolonsCollapse](../-i-less-important-state/semicolons-collapse.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [slicingExpressionsCollapse](../-i-state/slicing-expressions-collapse.md) | [main]<br>open override val [slicingExpressionsCollapse](../-i-state/slicing-expressions-collapse.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [streamSpread](../-i-state/stream-spread.md) | [main]<br>open override val [streamSpread](../-i-state/stream-spread.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [varExpressionsCollapse](../-i-state/var-expressions-collapse.md) | [main]<br>open override val [varExpressionsCollapse](../-i-state/var-expressions-collapse.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
