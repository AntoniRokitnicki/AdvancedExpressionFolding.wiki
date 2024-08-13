//[advanced-expression-folding](../../../index.md)/[com.intellij.advancedExpressionFolding](../index.md)/[FoldingTest](index.md)

# FoldingTest

open class [FoldingTest](index.md) : [BaseTest](../-base-test/index.md)

#### Inheritors

| |
|---|
| [FullFoldingTest](../-full-folding-test/index.md) |

## Constructors

| | |
|---|---|
| [FoldingTest](-folding-test.md) | [test]<br>constructor() |

## Types

| Name | Summary |
|---|---|
| [RandomException](-random-exception/index.md) | [test]<br>class [RandomException](-random-exception/index.md)(t: [Throwable](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-throwable/index.html)) : AssumptionViolatedException |
| [TooComplexException](-too-complex-exception/index.md) | [test]<br>class [TooComplexException](-too-complex-exception/index.md) : AssumptionViolatedException |

## Functions

| Name | Summary |
|---|---|
| [assignState](assign-state.md) | [test]<br>open fun [assignState](assign-state.md)(turnOnProperties: [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;out [KMutableProperty0](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.reflect/-k-mutable-property0/index.html)&lt;[Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)&gt;&gt;) |
| [doFoldingTest](do-folding-test.md) | [test]<br>open fun [doFoldingTest](do-folding-test.md)(vararg turnOnProperties: [KMutableProperty0](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.reflect/-k-mutable-property0/index.html)&lt;[Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)&gt;, dynamic: IDynamicDataProvider = TestDynamicDataProvider()) |
| [testAppendSetterInterpolatedStringTestData](test-append-setter-interpolated-string-test-data.md) | [test]<br>@Test<br>fun [testAppendSetterInterpolatedStringTestData](test-append-setter-interpolated-string-test-data.md)()<br>[data.AppendSetterInterpolatedStringTestData](../../data/[test]-append-setter-interpolated-string-test-data/index.md) |
| [testArithmeticExpressionsTestData](test-arithmetic-expressions-test-data.md) | [test]<br>@Test<br>fun [testArithmeticExpressionsTestData](test-arithmetic-expressions-test-data.md)()<br>[data.ArithmeticExpressionsTestData](../../data/[test]-arithmetic-expressions-test-data/index.md) |
| [testAssertTestData](test-assert-test-data.md) | [test]<br>@Test<br>fun [testAssertTestData](test-assert-test-data.md)()<br>[data.AssertTestData](../../data/[test]-assert-test-data/index.md) |
| [testCompactControlFlowTestData](test-compact-control-flow-test-data.md) | [test]<br>@Test<br>fun [testCompactControlFlowTestData](test-compact-control-flow-test-data.md)()<br>[data.CompactControlFlowTestData](../../data/[test]-compact-control-flow-test-data/index.md) |
| [testConcatenationTestData](test-concatenation-test-data.md) | [test]<br>@Test<br>fun [testConcatenationTestData](test-concatenation-test-data.md)()<br>[data.ConcatenationTestData](../../data/[test]-concatenation-test-data/index.md) |
| [testConstTestData](test-const-test-data.md) | [test]<br>@Test<br>fun [testConstTestData](test-const-test-data.md)()<br>[data.ConstTestData](../../data/[test]-const-test-data/index.md) |
| [testControlFlowMultiStatementTestData](test-control-flow-multi-statement-test-data.md) | [test]<br>@Test<br>fun [testControlFlowMultiStatementTestData](test-control-flow-multi-statement-test-data.md)()<br>[data.ControlFlowMultiStatementTestData](../../data/[test]-control-flow-multi-statement-test-data/index.md) |
| [testControlFlowSingleStatementTestData](test-control-flow-single-statement-test-data.md) | [test]<br>@Test<br>fun [testControlFlowSingleStatementTestData](test-control-flow-single-statement-test-data.md)()<br>[data.ControlFlowSingleStatementTestData](../../data/[test]-control-flow-single-statement-test-data/index.md) |
| [testDestructuringAssignmentArrayTestData](test-destructuring-assignment-array-test-data.md) | [test]<br>@Test<br>fun [testDestructuringAssignmentArrayTestData](test-destructuring-assignment-array-test-data.md)()<br>[data.DestructuringAssignmentArrayTestData](../../data/[test]-destructuring-assignment-array-test-data/index.md) |
| [testDestructuringAssignmentArrayWithoutValTestData](test-destructuring-assignment-array-without-val-test-data.md) | [test]<br>@Test<br>open fun [testDestructuringAssignmentArrayWithoutValTestData](test-destructuring-assignment-array-without-val-test-data.md)()<br>[data.DestructuringAssignmentArrayWithoutValTestData](../../data/[test]-destructuring-assignment-array-without-val-test-data/index.md) |
| [testDestructuringAssignmentListTestData](test-destructuring-assignment-list-test-data.md) | [test]<br>@Test<br>fun [testDestructuringAssignmentListTestData](test-destructuring-assignment-list-test-data.md)()<br>[data.DestructuringAssignmentListTestData](../../data/[test]-destructuring-assignment-list-test-data/index.md) |
| [testDestructuringAssignmentListWithoutValTestData](test-destructuring-assignment-list-without-val-test-data.md) | [test]<br>@Test<br>open fun [testDestructuringAssignmentListWithoutValTestData](test-destructuring-assignment-list-without-val-test-data.md)()<br>[data.DestructuringAssignmentListWithoutValTestData](../../data/[test]-destructuring-assignment-list-without-val-test-data/index.md) |
| [testDynamicTestData](test-dynamic-test-data.md) | [test]<br>@Test<br>fun [testDynamicTestData](test-dynamic-test-data.md)()<br>[data.DynamicTestData](../../data/[test]-dynamic-test-data/index.md) |
| [testElvisTestData](test-elvis-test-data.md) | [test]<br>@Test<br>fun [testElvisTestData](test-elvis-test-data.md)()<br>[data.ElvisTestData](../../data/[test]-elvis-test-data/index.md) |
| [testEmojifyTestData](test-emojify-test-data.md) | [test]<br>@Test<br>fun [testEmojifyTestData](test-emojify-test-data.md)()<br>[data.EmojifyTestData](../../data/-emojify-test-data/index.md) |
| [testEqualsCompareTestData](test-equals-compare-test-data.md) | [test]<br>@Test<br>fun [testEqualsCompareTestData](test-equals-compare-test-data.md)()<br>[data.EqualsCompareTestData](../../data/[test]-equals-compare-test-data/index.md) |
| [testExperimentalTestData](test-experimental-test-data.md) | [test]<br>@Test<br>fun [testExperimentalTestData](test-experimental-test-data.md)()<br>[data.ExperimentalTestData](../../data/[test]-experimental-test-data/index.md) |
| [testExpressionFuncTestData](test-expression-func-test-data.md) | [test]<br>@Test<br>fun [testExpressionFuncTestData](test-expression-func-test-data.md)()<br>[data.ExpressionFuncTestData](../../data/[test]-expression-func-test-data/index.md) |
| [testFieldShiftBuilder](test-field-shift-builder.md) | [test]<br>@Test<br>fun [testFieldShiftBuilder](test-field-shift-builder.md)()<br>[data.FieldShiftBuilder](../../data/[test]-field-shift-builder/index.md) |
| [testFieldShiftFields](test-field-shift-fields.md) | [test]<br>@Test<br>fun [testFieldShiftFields](test-field-shift-fields.md)()<br>[data.FieldShiftFields](../../data/[test]-field-shift-fields/index.md) |
| [testFieldShiftSetters](test-field-shift-setters.md) | [test]<br>@Test<br>fun [testFieldShiftSetters](test-field-shift-setters.md)()<br>[data.FieldShiftSetters](../../data/[test]-field-shift-setters/index.md) |
| [testFinalEmojiTestData](test-final-emoji-test-data.md) | [test]<br>@Test<br>fun [testFinalEmojiTestData](test-final-emoji-test-data.md)()<br>[data.FinalEmojiTestData](../../data/[test]-final-emoji-test-data/index.md) |
| [testFinalRemovalTestData](test-final-removal-test-data.md) | [test]<br>@Test<br>fun [testFinalRemovalTestData](test-final-removal-test-data.md)()<br>[data.FinalRemovalTestData](../../data/[test]-final-removal-test-data/index.md) |
| [testForRangeTestData](test-for-range-test-data.md) | [test]<br>@Test<br>fun [testForRangeTestData](test-for-range-test-data.md)()<br>[data.ForRangeTestData](../../data/[test]-for-range-test-data/index.md) |
| [testGetSetPutTestData](test-get-set-put-test-data.md) | [test]<br>@Test<br>fun [testGetSetPutTestData](test-get-set-put-test-data.md)()<br>[data.GetSetPutTestData](../../data/[test]-get-set-put-test-data/index.md) |
| [testGetterSetterTestData](test-getter-setter-test-data.md) | [test]<br>@Test<br>fun [testGetterSetterTestData](test-getter-setter-test-data.md)()<br>[data.GetterSetterTestData](../../data/[test]-getter-setter-test-data/index.md) |
| [testIfNullSafeData](test-if-null-safe-data.md) | [test]<br>@Test<br>fun [testIfNullSafeData](test-if-null-safe-data.md)()<br>[data.IfNullSafeData](../../data/[test]-if-null-safe-data/index.md) |
| [testInterfaceExtensionPropertiesTestData](test-interface-extension-properties-test-data.md) | [test]<br>@Test<br>fun [testInterfaceExtensionPropertiesTestData](test-interface-extension-properties-test-data.md)()<br>[data.InterfaceExtensionPropertiesTestData](../../data/[test]-interface-extension-properties-test-data/index.md) |
| [testInterpolatedStringTestData](test-interpolated-string-test-data.md) | [test]<br>@Test<br>fun [testInterpolatedStringTestData](test-interpolated-string-test-data.md)()<br>[data.InterpolatedStringTestData](../../data/[test]-interpolated-string-test-data/index.md) |
| [testLetReturnIt](test-let-return-it.md) | [test]<br>@Test<br>fun [testLetReturnIt](test-let-return-it.md)()<br>data.LetReturnIt |
| [testLocalDateLiteralPostfixTestData](test-local-date-literal-postfix-test-data.md) | [test]<br>@Test<br>fun [testLocalDateLiteralPostfixTestData](test-local-date-literal-postfix-test-data.md)()<br>[data.LocalDateLiteralPostfixTestData](../../data/[test]-local-date-literal-postfix-test-data/index.md) |
| [testLocalDateLiteralTestData](test-local-date-literal-test-data.md) | [test]<br>@Test<br>fun [testLocalDateLiteralTestData](test-local-date-literal-test-data.md)()<br>[data.LocalDateLiteralTestData](../../data/[test]-local-date-literal-test-data/index.md) |
| [testLocalDateTestData](test-local-date-test-data.md) | [test]<br>@Test<br>fun [testLocalDateTestData](test-local-date-test-data.md)()<br>[data.LocalDateTestData](../../data/[test]-local-date-test-data/index.md) |
| [testLogBrackets](test-log-brackets.md) | [test]<br>@Test<br>fun [testLogBrackets](test-log-brackets.md)()<br>[data.LogBrackets](../../data/[test]-log-brackets/index.md) |
| [testLombokDirtyOffTestData](test-lombok-dirty-off-test-data.md) | [test]<br>@Test<br>fun [testLombokDirtyOffTestData](test-lombok-dirty-off-test-data.md)()<br>[data.LombokDirtyOffTestData](../../data/[test]-lombok-dirty-off-test-data/index.md) |
| [testLombokTestData](test-lombok-test-data.md) | [test]<br>@Test<br>fun [testLombokTestData](test-lombok-test-data.md)()<br>[data.LombokTestData](../../data/-lombok-test-data/index.md) |
| [testLombokUsageTestData](test-lombok-usage-test-data.md) | [test]<br>@Test<br>fun [testLombokUsageTestData](test-lombok-usage-test-data.md)() |
| [testNullableAnnotationCheckNotNullTestData](test-nullable-annotation-check-not-null-test-data.md) | [test]<br>@Test<br>fun [testNullableAnnotationCheckNotNullTestData](test-nullable-annotation-check-not-null-test-data.md)()<br>[data.NullableAnnotationCheckNotNullTestData](../../data/-nullable-annotation-check-not-null-test-data/index.md) |
| [testNullableAnnotationTestData](test-nullable-annotation-test-data.md) | [test]<br>@Test<br>fun [testNullableAnnotationTestData](test-nullable-annotation-test-data.md)()<br>[data.NullableAnnotationTestData](../../data/-nullable-annotation-test-data/index.md) |
| [testOptionalTestData](test-optional-test-data.md) | [test]<br>@Test<br>fun [testOptionalTestData](test-optional-test-data.md)()<br>[data.OptionalTestData](../../data/[test]-optional-test-data/index.md) |
| [testPrintlnTestData](test-println-test-data.md) | [test]<br>@Test<br>fun [testPrintlnTestData](test-println-test-data.md)()<br>data.PrintlnTestData |
| [testSemicolonTestData](test-semicolon-test-data.md) | [test]<br>@Test<br>fun [testSemicolonTestData](test-semicolon-test-data.md)()<br>[data.SemicolonTestData](../../data/[test]-semicolon-test-data/index.md) |
| [testSliceTestData](test-slice-test-data.md) | [test]<br>@Test<br>fun [testSliceTestData](test-slice-test-data.md)()<br>[data.SliceTestData](../../data/[test]-slice-test-data/index.md) |
| [testSpreadTestData](test-spread-test-data.md) | [test]<br>@Test<br>fun [testSpreadTestData](test-spread-test-data.md)()<br>[data.SpreadTestData](../../data/[test]-spread-test-data/index.md) |
| [testStringBuilderTestData](test-string-builder-test-data.md) | [test]<br>@Test<br>fun [testStringBuilderTestData](test-string-builder-test-data.md)()<br>[data.StringBuilderTestData](../../data/[test]-string-builder-test-data/index.md) |
| [testTypeCastTestData](test-type-cast-test-data.md) | [test]<br>@Test<br>fun [testTypeCastTestData](test-type-cast-test-data.md)()<br>[data.TypeCastTestData](../../data/[test]-type-cast-test-data/index.md) |
| [testVarTestData](test-var-test-data.md) | [test]<br>@Test<br>fun [testVarTestData](test-var-test-data.md)()<br>[data.VarTestData](../../data/[test]-var-test-data/index.md) |
