//[advanced-expression-folding](../../../index.md)/[com.intellij.advancedExpressionFolding](../index.md)/[CrazyFoldingTest](index.md)

# CrazyFoldingTest

[test]\
@EnabledIfEnvironmentVariable(named = &quot;dev-mode&quot;, matches = &quot;1&quot;)

class [CrazyFoldingTest](index.md) : [BaseTest](../-base-test/index.md)

## Constructors

| | |
|---|---|
| [CrazyFoldingTest](-crazy-folding-test.md) | [test]<br>constructor() |

## Types

| Name | Summary |
|---|---|
| [Companion](-companion/index.md) | [test]<br>object [Companion](-companion/index.md) |
| [TooComplexException](-too-complex-exception/index.md) | [test]<br>class [TooComplexException](-too-complex-exception/index.md) : AssumptionViolatedException |

## Functions

| Name | Summary |
|---|---|
| [doCrazyTest](do-crazy-test.md) | [test]<br>fun [doCrazyTest](do-crazy-test.md)(message: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), dir: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)) |
| [testLombokTestData](test-lombok-test-data.md) | [test]<br>@ParameterizedTest<br>@MethodSource(value = [&quot;permutations&quot;])<br>fun [testLombokTestData](test-lombok-test-data.md)(booleans: [BooleanArray](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean-array/index.html), props: [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[KMutableProperty](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.reflect/-k-mutable-property/index.html)&lt;*&gt;&gt;) |
