//[advanced-expression-folding](../../../index.md)/[com.intellij.advancedExpressionFolding.extension](../index.md)/[BaseExtension](index.md)

# BaseExtension

abstract class [BaseExtension](index.md) : [AdvancedExpressionFoldingSettings.StateDelegate](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-state-delegate/index.md)

#### Inheritors

| |
|---|
| [PsiCatchSectionExt](../-psi-catch-section-ext/index.md) |
| [PsiTypeCastExpressionExt](../-psi-type-cast-expression-ext/index.md) |
| [PsiCodeBlockExt](../-psi-code-block-ext/index.md) |
| [PsiArrayAccessExpressionExt](../-psi-array-access-expression-ext/index.md) |
| [PsiVariableExt](../-psi-variable-ext/index.md) |
| [BuilderShiftExt](../-builder-shift-ext/index.md) |
| [ExperimentalExt](../-experimental-ext/index.md) |
| [FieldShiftExt](../-field-shift-ext/index.md) |
| [FieldShiftExt2](../-field-shift-ext2/index.md) |
| [IfNullSafeExt](../-if-null-safe-ext/index.md) |
| [KeywordExt](../-keyword-ext/index.md) |
| [LetReturnExt](../-let-return-ext/index.md) |
| [LoggerBracketsExt](../-logger-brackets-ext/index.md) |
| [MethodReferenceExt](../-method-reference-ext/index.md) |
| [NullableExt](../-nullable-ext/index.md) |
| [PrintlnExt](../-println-ext/index.md) |
| [PsiClassExt](../-psi-class-ext/index.md) |
| [PsiDeclarationStatementEx](../-psi-declaration-statement-ex/index.md) |
| [TokenExt](../-token-ext/index.md) |
| [AbstractMethodCall](../../com.intellij.advancedExpressionFolding.extension.methodcall/-abstract-method-call/index.md) |
| [MethodCallFactory](../../com.intellij.advancedExpressionFolding.extension.methodcall/-method-call-factory/index.md) |
| [LombokExt](../../com.intellij.advancedExpressionFolding.extension.lombok/-lombok-ext/index.md) |

## Constructors

| | |
|---|---|
| [BaseExtension](-base-extension.md) | [main]<br>constructor() |

## Types

| Name | Summary |
|---|---|
| [Companion](-companion/index.md) | [main]<br>object [Companion](-companion/index.md) |

## Properties

| Name | Summary |
|---|---|
| [arithmeticExpressions](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-less-important-state/arithmetic-expressions.md) | [main]<br>open override val [arithmeticExpressions](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-less-important-state/arithmetic-expressions.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [assertsCollapse](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-state/asserts-collapse.md) | [main]<br>open override val [assertsCollapse](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-state/asserts-collapse.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [castExpressionsCollapse](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-state/cast-expressions-collapse.md) | [main]<br>open override val [castExpressionsCollapse](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-state/cast-expressions-collapse.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [checkExpressionsCollapse](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-state/check-expressions-collapse.md) | [main]<br>open override val [checkExpressionsCollapse](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-state/check-expressions-collapse.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [compactControlFlowSyntaxCollapse](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-state/compact-control-flow-syntax-collapse.md) | [main]<br>open override val [compactControlFlowSyntaxCollapse](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-state/compact-control-flow-syntax-collapse.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [comparingExpressionsCollapse](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-state/comparing-expressions-collapse.md) | [main]<br>open override val [comparingExpressionsCollapse](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-state/comparing-expressions-collapse.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [comparingLocalDatesCollapse](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-state/comparing-local-dates-collapse.md) | [main]<br>open override val [comparingLocalDatesCollapse](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-state/comparing-local-dates-collapse.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [concatenationExpressionsCollapse](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-state/concatenation-expressions-collapse.md) | [main]<br>open override val [concatenationExpressionsCollapse](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-state/concatenation-expressions-collapse.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [const](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-state/const.md) | [main]<br>open override val [const](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-state/const.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [controlFlowMultiStatementCodeBlockCollapse](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-less-important-state/control-flow-multi-statement-code-block-collapse.md) | [main]<br>open override val [controlFlowMultiStatementCodeBlockCollapse](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-less-important-state/control-flow-multi-statement-code-block-collapse.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [controlFlowSingleStatementCodeBlockCollapse](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-less-important-state/control-flow-single-statement-code-block-collapse.md) | [main]<br>open override val [controlFlowSingleStatementCodeBlockCollapse](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-less-important-state/control-flow-single-statement-code-block-collapse.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [destructuring](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-less-important-state/destructuring.md) | [main]<br>open override val [destructuring](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-less-important-state/destructuring.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [dynamic](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-less-important-state/dynamic.md) | [main]<br>open override val [dynamic](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-less-important-state/dynamic.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [emojify](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-less-important-state/emojify.md) | [main]<br>open override val [emojify](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-less-important-state/emojify.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [experimental](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-less-important-state/experimental.md) | [main]<br>open override var [experimental](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-less-important-state/experimental.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [expressionFunc](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-less-important-state/expression-func.md) | [main]<br>open override val [expressionFunc](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-less-important-state/expression-func.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [fieldShift](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-state/field-shift.md) | [main]<br>open override val [fieldShift](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-state/field-shift.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [fieldShiftOld](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-less-important-state/field-shift-old.md) | [main]<br>open override val [fieldShiftOld](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-less-important-state/field-shift-old.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [finalEmoji](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-less-important-state/final-emoji.md) | [main]<br>open override val [finalEmoji](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-less-important-state/final-emoji.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [finalRemoval](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-less-important-state/final-removal.md) | [main]<br>open override val [finalRemoval](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-less-important-state/final-removal.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [getExpressionsCollapse](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-state/get-expressions-collapse.md) | [main]<br>open override val [getExpressionsCollapse](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-state/get-expressions-collapse.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [getSetExpressionsCollapse](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-state/get-set-expressions-collapse.md) | [main]<br>open override val [getSetExpressionsCollapse](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-state/get-set-expressions-collapse.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [ifNullSafe](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-state/if-null-safe.md) | [main]<br>open override val [ifNullSafe](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-state/if-null-safe.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [interfaceExtensionProperties](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-less-important-state/interface-extension-properties.md) | [main]<br>open override val [interfaceExtensionProperties](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-less-important-state/interface-extension-properties.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [kotlinQuickReturn](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-state/kotlin-quick-return.md) | [main]<br>open override val [kotlinQuickReturn](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-state/kotlin-quick-return.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [localDateLiteralCollapse](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-less-important-state/local-date-literal-collapse.md) | [main]<br>open override val [localDateLiteralCollapse](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-less-important-state/local-date-literal-collapse.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [localDateLiteralPostfixCollapse](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-less-important-state/local-date-literal-postfix-collapse.md) | [main]<br>open override val [localDateLiteralPostfixCollapse](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-less-important-state/local-date-literal-postfix-collapse.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [logFolding](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-state/log-folding.md) | [main]<br>open override val [logFolding](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-state/log-folding.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [lombok](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-state/lombok.md) | [main]<br>open override val [lombok](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-state/lombok.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [lombokDirtyOff](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-less-important-state/lombok-dirty-off.md) | [main]<br>open override val [lombokDirtyOff](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-less-important-state/lombok-dirty-off.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [nullable](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-state/nullable.md) | [main]<br>open override val [nullable](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-state/nullable.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [optional](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-state/optional.md) | [main]<br>open override val [optional](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-state/optional.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [println](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-state/println.md) | [main]<br>open override val [println](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-state/println.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [rangeExpressionsCollapse](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-state/range-expressions-collapse.md) | [main]<br>open override val [rangeExpressionsCollapse](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-state/range-expressions-collapse.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [semicolonsCollapse](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-less-important-state/semicolons-collapse.md) | [main]<br>open override val [semicolonsCollapse](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-less-important-state/semicolons-collapse.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [slicingExpressionsCollapse](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-state/slicing-expressions-collapse.md) | [main]<br>open override val [slicingExpressionsCollapse](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-state/slicing-expressions-collapse.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [streamSpread](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-state/stream-spread.md) | [main]<br>open override val [streamSpread](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-state/stream-spread.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [varExpressionsCollapse](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-state/var-expressions-collapse.md) | [main]<br>open override val [varExpressionsCollapse](../../com.intellij.advancedExpressionFolding/-advanced-expression-folding-settings/-i-state/var-expressions-collapse.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |

## Functions

| Name | Summary |
|---|---|
| [getAnyExpression](get-any-expression.md) | [main]<br>fun [getAnyExpression](get-any-expression.md)(element: PsiElement, document: Document = element.containingFile.viewProvider.document): [Expression](../../com.intellij.advancedExpressionFolding.expression/-expression/index.md) |
| [getAnyExpressions](get-any-expressions.md) | [main]<br>fun &lt;[T](get-any-expressions.md) : PsiElement?&gt; [getAnyExpressions](get-any-expressions.md)(expressions: [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;[T](get-any-expressions.md)?&gt;?, document: Document? = expressions?.firstOrNull()?.containingFile?.viewProvider?.document): [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[Expression](../../com.intellij.advancedExpressionFolding.expression/-expression/index.md)&gt; |
| [getNonSyntheticExpression](get-non-synthetic-expression.md) | [main]<br>fun [getNonSyntheticExpression](get-non-synthetic-expression.md)(element: PsiElement, document: Document = element.containingFile.viewProvider.document): [Expression](../../com.intellij.advancedExpressionFolding.expression/-expression/index.md)? |
