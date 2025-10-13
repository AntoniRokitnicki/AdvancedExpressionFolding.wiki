# Advanced Expression Folding Options

Advanced Expression Folding exposes a large set of folding switches. Use this page to compare what each toggle does and jump straight to the details you care about.

[[TOC]]

## Feature overview
| Feature | Category | Summary | Status | Examples |
| --- | --- | --- | --- | --- |
| `getSetExpressionsCollapse` | Collections, Strings & Math | Treats paired getters and setters as a single property-like access. | **Stable** | [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/GetterSetterTestData.java) · [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/GetterSetterTestData-folded.java) |
| `varExpressionsCollapse` | Kotlin-style Syntax & Language Sugar | Collapses Java variable declarations into Kotlin-like `var`/`val` forms. | **Stable** | [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/VarTestData.java) · [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/VarTestData-folded.java) |
| `compactControlFlowSyntaxCollapse` | Control Flow & Assertions | Rewrites control-flow conditions into compact Golang-style `if` syntax. | **Stable** | [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/CompactControlFlowTestData.java) · [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/CompactControlFlowTestData-folded.java) |
| `getExpressionsCollapse` | Collections, Strings & Math | Simplifies list and map access/modification along with literal constructs. | **Stable** | [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/GetSetPutTestData.java) · [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/GetSetPutTestData-folded.java) |
| `concatenationExpressionsCollapse` | Collections, Strings & Math | Folds StringBuilder, collection add/remove and stream concatenations. | **Stable** | [StringBuilder Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/StringBuilderTestData.java) · [StringBuilder Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/StringBuilderTestData-folded.java) |
| `slicingExpressionsCollapse` | Collections, Strings & Math | Collapses `List.subList` and `String.substring` style slices. | **Stable** | [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/SliceTestData.java) · [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/SliceTestData-folded.java) |
| `comparingExpressionsCollapse` | Collections, Strings & Math | Rewrites `equals`/`compareTo` calls into terse comparison syntax. | **Stable** | [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/EqualsCompareTestData.java) · [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/EqualsCompareTestData-folded.java) |
| `comparingLocalDatesCollapse` | Collections, Strings & Math | Provides shorthand for `java.time` comparison helpers. | **Stable** | [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/LocalDateTestData.java) · [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/LocalDateTestData-folded.java) |
| `localDateLiteralCollapse` | Collections, Strings & Math | Displays `LocalDate.of` expressions as ISO-style literals. | **Stable** | [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/LocalDateLiteralTestData.java) · [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/LocalDateLiteralTestData-folded.java) |
| `localDateLiteralPostfixCollapse` | Collections, Strings & Math | Enables postfix `LocalDate` literal syntax (e.g. `2018Y-02M-12D`). | **Stable** | [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/LocalDateLiteralPostfixTestData.java) · [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/LocalDateLiteralPostfixTestData-folded.java) |
| `castExpressionsCollapse` | Collections, Strings & Math | Simplifies explicit type casts into more concise expressions. | **Stable** | [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/TypeCastTestData.java) · [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/TypeCastTestData-folded.java) |
| `rangeExpressionsCollapse` | Kotlin-style Syntax & Language Sugar | Turns `for` loops and range expressions into Kotlin-like syntax. | **Stable** | [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/ForRangeTestData.java) · [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/ForRangeTestData-folded.java) |
| `checkExpressionsCollapse` | Null-safety & Optionals | Provides Kotlin-style null-safe calls (`?.`, `?:`). | **Stable** | [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/ElvisTestData.java) · [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/ElvisTestData-folded.java) |
| `ifNullSafe` | Null-safety & Optionals | Extends null-safe conditional logic for cleaner branching. | **Stable** | [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/IfNullSafeData.java) · [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/IfNullSafeData-folded.java) |
| `kotlinQuickReturn` | Kotlin-style Syntax & Language Sugar | Enables concise Kotlin-style quick-return expressions. | **Stable** | [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/LetReturnIt.java) · [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/LetReturnIt-folded.java) |
| `assertsCollapse` | Control Flow & Assertions | Simplifies Java `assert` statements. | **Stable** | [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/AssertTestData.java) · [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/AssertTestData-folded.java) |
| `optional` | Null-safety & Optionals | Displays `Optional` usage as Kotlin-style null-safe operations. | **Stable** | [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/OptionalTestData.java) · [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/OptionalTestData-folded.java) |
| `streamSpread` | Collections, Strings & Math | Shows stream operations as Groovy-like spread operators. | **Stable** | [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/SpreadTestData.java) · [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/SpreadTestData-folded.java) |
| `lombok` | Lombok Helpers | Renders Java beans with Lombok-style annotations. | **Stable** | [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/LombokTestData.java) · [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/LombokTestData-folded.java) |
| `logFolding` | Logging & Formatting | Collapses log statements for cleaner logging blocks. | **Stable** | [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/LogBrackets.java) · [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/LogBrackets-folded.java) |
| `fieldShift` | Structural & Boilerplate Reduction | Streamlines field initialization and builder patterns. | **Stable** | [Builder Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/FieldShiftBuilder.java) · [Builder Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/FieldShiftBuilder-folded.java) |
| `destructuring` | Collections, Strings & Math | Adds destructuring assignments for arrays and lists. | **Stable** | [Array Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/DestructuringAssignmentArrayTestData.java) · [Array Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/DestructuringAssignmentArrayTestData-folded.java) |
| `println` | Logging & Formatting | Simplifies `System.out.println` to `println`. | **Stable** | [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/PrintlnTestData.java) · [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/PrintlnTestData-folded.java) |
| `controlFlowSingleStatementCodeBlockCollapse` | Control Flow & Assertions | Removes braces from single-statement control-flow blocks in read-only files. | **Read-only** | [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/ControlFlowSingleStatementTestData.java) · [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/ControlFlowSingleStatementTestData-folded.java) |
| `controlFlowMultiStatementCodeBlockCollapse` | Control Flow & Assertions | Collapses multi-statement code blocks in read-only files. | **Deprecated** | [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/ControlFlowMultiStatementTestData.java) · [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/ControlFlowMultiStatementTestData-folded.java) |
| `semicolonsCollapse` | Logging & Formatting | Removes semicolons in read-only files. | **Read-only** | [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/SemicolonTestData.java) · [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/SemicolonTestData-folded.java) |
| `const` | Logging & Formatting | Shows `static final` fields as Kotlin-style `const`. | **Stable** | [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/ConstTestData.java) · [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/ConstTestData-folded.java) |
| `nullable` | Null-safety & Optionals | Converts `@NotNull`/`@Nullable` annotations to Kotlin-style hints. | **Stable** | [Annotations Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/NullableAnnotationTestData.java) · [Annotations Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/NullableAnnotationTestData-folded.java) |
| `finalRemoval` | Logging & Formatting | Drops the `final` modifier everywhere except fields. | **Stable** | [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/FinalRemovalTestData.java) · [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/FinalRemovalTestData-folded.java) |
| `finalEmoji` | Logging & Formatting | Replaces `final` with a lock emoji. | **Stable** | [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/FinalEmojiTestData.java) · [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/FinalEmojiTestData-folded.java) |
| `lombokDirtyOff` | Lombok Helpers | Keeps Lombok-folding disabled for "dirty" getters/setters. | **Stable** | [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/LombokDirtyOffTestData.java) · [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/LombokDirtyOffTestData-folded.java) |
| `lombokPatternOff` | Lombok Helpers | Disables Lombok folding for classes matching a custom pattern. | **Stable** | [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/LombokPatternOffTestData.java) · [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/LombokPatternOffTestData-folded.java) |
| `expressionFunc` | Kotlin-style Syntax & Language Sugar | Converts single-expression functions into expression bodies. | **Stable** | [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/ExpressionFuncTestData.java) · [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/ExpressionFuncTestData-folded.java) |
| `dynamic` | Advanced & Configurable | Applies dynamic method names from `$user.home/dynamic-ajf2.toml`. | **Config-dependent** | [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/DynamicTestData.java) · [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/DynamicTestData-folded.java) |
| `arithmeticExpressions` | Collections, Strings & Math | Collapses BigDecimal/BigInteger/Math expressions. | **Stable** | [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/ArithmeticExpressionsTestData.java) · [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/ArithmeticExpressionsTestData-folded.java) |
| `emojify` | Logging & Formatting | Replaces selected code elements with emojis. | **Stable** | [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/EmojifyTestData.java) · [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/EmojifyTestData-folded.java) |
| `interfaceExtensionProperties` | Structural & Boilerplate Reduction | Converts interface getters/setters into extension properties. | **Stable** | [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/InterfaceExtensionPropertiesTestData.java) · [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/InterfaceExtensionPropertiesTestData-folded.java) |
| `patternMatchingInstanceof` | Control Flow & Assertions | Uses pattern matching for `instanceof` (JEP 394). | **Stable** | [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/PatternMatchingInstanceofTestData.java) · [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/PatternMatchingInstanceofTestData-folded.java) |
| `summaryParentOverride` | Structural & Boilerplate Reduction | Displays folded summaries of overridden parent methods. | **Stable** | [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/SummaryParentOverrideTestData.java) · [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/SummaryParentOverrideTestData-folded.java) |
| `constructorReferenceNotation` | Structural & Boilerplate Reduction | Simplifies constructor references and inline field initialisation. | **Stable** | [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/ConstructorReferenceNotationTestData.java) · [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/ConstructorReferenceNotationTestData-folded.java) |
| `methodDefaultParameters` | Control Flow & Assertions | Shows overloaded methods with inline default parameter values. | **Stable** | [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/MethodDefaultParametersTestData.java) · [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/MethodDefaultParametersTestData-folded.java) |
| `pseudoAnnotations` | Advanced & Configurable | Provides pseudo-annotations like `@Main` for quick entry points. | **Stable** | [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/PseudoAnnotationsMainTestData.java) · [Test](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/test/com/intellij/advancedExpressionFolding/MainAnnotationCompletionContributorTest.kt) |
| `overrideHide` | Structural & Boilerplate Reduction | Hides `@Override` annotations to cut down on noise. | **Stable** | [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/OverrideHideTestData.java) · [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/OverrideHideTestData-folded.java) |
| `suppressWarningsHide` | Structural & Boilerplate Reduction | Hides `@SuppressWarnings` annotations on methods. | **Stable** | [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/SuppressWarningsHideTestData.java) · [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/SuppressWarningsHideTestData-folded.java) |
| `experimental` | Advanced & Configurable | Bundle of opt-in experimental folds. | **Experimental** | [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/ExperimentalTestData.java) · [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/ExperimentalTestData-folded.java) |

## Null-safety & Optionals

### `checkExpressionsCollapse`
> **Status:** Stable

Collapses null-safe calls into Kotlin-style `?.` and Elvis (`?:`) operators.

- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/ElvisTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/ElvisTestData-folded.java)

### `ifNullSafe`
> **Status:** Stable

Extends conditional null-safety, enabling concise chaining of guarded `if` statements.

- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/IfNullSafeData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/IfNullSafeData-folded.java)
- [Documentation](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/wiki/Extended-null-safe-ifs)

### `optional`
> **Status:** Stable

Presents `Optional` usage through Kotlin-like null-safe chains to reduce ceremony.

- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/OptionalTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/OptionalTestData-folded.java)

### `nullable`
> **Status:** Stable

Maps `@NotNull`/`@Nullable` annotations and helper calls to Kotlin-inspired type hints.

- [Annotations Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/NullableAnnotationTestData.java)
- [Annotations Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/NullableAnnotationTestData-folded.java)
- [checkNotNull Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/NullableAnnotationCheckNotNullTestData.java)
- [checkNotNull Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/NullableAnnotationCheckNotNullTestData-folded.java)
- [Documentation](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/wiki/nullable)

## Kotlin-style Syntax & Language Sugar

### `varExpressionsCollapse`
> **Status:** Stable

Wraps local variable declarations in Kotlin-like `var`/`val` syntax while preserving semantics.

- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/VarTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/VarTestData-folded.java)

### `rangeExpressionsCollapse`
> **Status:** Stable

Folds range-based loops and iterables into `..`, `until`, and `downTo`-style constructs.

- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/ForRangeTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/ForRangeTestData-folded.java)

### `kotlinQuickReturn`
> **Status:** Stable

Replaces verbose early returns with concise Kotlin quick-return expressions.

- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/LetReturnIt.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/LetReturnIt-folded.java)

### `expressionFunc`
> **Status:** Stable

Shortens single-expression methods into expression bodies for terser function declarations.

- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/ExpressionFuncTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/ExpressionFuncTestData-folded.java)

## Collections, Strings & Math

### `getSetExpressionsCollapse`
> **Status:** Stable

Treats getter/setter pairs as Kotlin-style properties and collapses them into property access.

- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/GetterSetterTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/GetterSetterTestData-folded.java)

### `getExpressionsCollapse`
> **Status:** Stable

Collapses list/map get, set, and put expressions plus literal initialisers into compact forms.

- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/GetSetPutTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/GetSetPutTestData-folded.java)

### `concatenationExpressionsCollapse`
> **Status:** Stable

Reduces StringBuilder, collection mutation, interpolation, and stream concatenation boilerplate.

- [StringBuilder Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/StringBuilderTestData.java)
- [StringBuilder Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/StringBuilderTestData-folded.java)
- [Interpolated String Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/InterpolatedStringTestData.java)
- [Interpolated String Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/InterpolatedStringTestData-folded.java)
- [Append Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/AppendSetterInterpolatedStringTestData.java)
- [Append Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/AppendSetterInterpolatedStringTestData-folded.java)
- [Concatenation Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/ConcatenationTestData.java)
- [Concatenation Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/ConcatenationTestData-folded.java)

### `slicingExpressionsCollapse`
> **Status:** Stable

Turns `subList` and `substring` calls into friendlier slice notations.

- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/SliceTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/SliceTestData-folded.java)

### `comparingExpressionsCollapse`
> **Status:** Stable

Simplifies equality and comparison logic into short, readable operators.

- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/EqualsCompareTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/EqualsCompareTestData-folded.java)

### `comparingLocalDatesCollapse`
> **Status:** Stable

Displays `isBefore`/`isAfter` checks in an expressive, human-readable form.

- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/LocalDateTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/LocalDateTestData-folded.java)

### `localDateLiteralCollapse`
> **Status:** Stable

Shows `LocalDate.of` invocations as inline ISO literals.

- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/LocalDateLiteralTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/LocalDateLiteralTestData-folded.java)

### `localDateLiteralPostfixCollapse`
> **Status:** Stable

Adds postfix literal support such as `2018Y-02M-12D` for `LocalDate` creation.

- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/LocalDateLiteralPostfixTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/LocalDateLiteralPostfixTestData-folded.java)

### `castExpressionsCollapse`
> **Status:** Stable

Transforms type casts into lighter-weight inline syntax.

- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/TypeCastTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/TypeCastTestData-folded.java)

### `arithmeticExpressions`
> **Status:** Stable

Shortens verbose BigDecimal/BigInteger and `Math` operations.

- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/ArithmeticExpressionsTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/ArithmeticExpressionsTestData-folded.java)

### `destructuring`
> **Status:** Stable

Brings destructuring assignment support to arrays and lists.

- [Array Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/DestructuringAssignmentArrayTestData.java)
- [Array Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/DestructuringAssignmentArrayTestData-folded.java)
- [List Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/DestructuringAssignmentListTestData.java)
- [List Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/DestructuringAssignmentListTestData-folded.java)
- [Documentation](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/wiki/Destructuring-assignment)

### `streamSpread`
> **Status:** Stable

Renders stream pipelines in a Groovy-style spread operator form.

- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/SpreadTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/SpreadTestData-folded.java)

## Control Flow & Assertions

### `compactControlFlowSyntaxCollapse`
> **Status:** Stable

Provides compact condition syntax similar to Golang's inline `if` declarations.

- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/CompactControlFlowTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/CompactControlFlowTestData-folded.java)

### `assertsCollapse`
> **Status:** Stable

Turns verbose `assert` blocks into short, expressive statements.

- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/AssertTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/AssertTestData-folded.java)

### `controlFlowSingleStatementCodeBlockCollapse`
> **Status:** Read-only (applies to read-only files only)

Removes redundant braces from single-statement control-flow blocks when editing is disabled.

- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/ControlFlowSingleStatementTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/ControlFlowSingleStatementTestData-folded.java)

### `controlFlowMultiStatementCodeBlockCollapse`
> **Status:** Deprecated

Folds multi-statement control-flow braces in read-only files. Prefer the single-statement variant.

- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/ControlFlowMultiStatementTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/ControlFlowMultiStatementTestData-folded.java)

### `methodDefaultParameters`
> **Status:** Stable

Shows overloaded methods with their default parameter values inline.

- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/MethodDefaultParametersTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/MethodDefaultParametersTestData-folded.java)
- [Documentation](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/wiki/MethodDefaultParameters)

### `patternMatchingInstanceof`
> **Status:** Stable

Applies Java pattern matching for `instanceof` (JEP 394) to reduce boilerplate casts.

- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/PatternMatchingInstanceofTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/PatternMatchingInstanceofTestData-folded.java)
- [Documentation](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/wiki/PatternMatchingInstanceof)

## Structural & Boilerplate Reduction

### `fieldShift`
> **Status:** Stable

Compacts field initialisation, builder pattern usage, and setter chains.

- [Builder Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/FieldShiftBuilder.java)
- [Builder Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/FieldShiftBuilder-folded.java)
- [Fields Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/FieldShiftFields.java)
- [Fields Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/FieldShiftFields-folded.java)
- [Setters Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/FieldShiftSetters.java)
- [Setters Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/FieldShiftSetters-folded.java)
- [Documentation](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/wiki/FieldShift)

### `summaryParentOverride`
> **Status:** Stable

Collapses overridden methods to a concise summary referencing the parent definition.

- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/SummaryParentOverrideTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/SummaryParentOverrideTestData-folded.java)

### `constructorReferenceNotation`
> **Status:** Stable

Provides shorthand for constructor references and compact field initialisers.

- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/ConstructorReferenceNotationTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/ConstructorReferenceNotationTestData-folded.java)
- [Documentation](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/wiki/ConstructorReferenceNotation)

### `interfaceExtensionProperties`
> **Status:** Stable

Transforms interface getters and setters into extension properties.

- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/InterfaceExtensionPropertiesTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/InterfaceExtensionPropertiesTestData-folded.java)

### `overrideHide`
> **Status:** Stable

Hides `@Override` annotations to keep method listings compact.

- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/OverrideHideTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/OverrideHideTestData-folded.java)

### `suppressWarningsHide`
> **Status:** Stable

Suppresses method-level `@SuppressWarnings` annotations from view.

- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/SuppressWarningsHideTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/SuppressWarningsHideTestData-folded.java)

## Lombok Helpers

### `lombok`
> **Status:** Stable

Displays beans and builders as if Lombok annotations were present.

- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/LombokTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/LombokTestData-folded.java)
- [Documentation](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/wiki/lombok)

### `lombokDirtyOff`
> **Status:** Stable

Keeps Lombok folding disabled for getters/setters modified beyond the generated defaults.

- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/LombokDirtyOffTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/LombokDirtyOffTestData-folded.java)

### `lombokPatternOff`
> **Status:** Stable

Disables Lombok folding for classes that match your configured patterns.

- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/LombokPatternOffTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/LombokPatternOffTestData-folded.java)

## Logging & Formatting

### `logFolding`
> **Status:** Stable

Collapses multi-line logging statements into compact readable forms.

- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/LogBrackets.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/LogBrackets-folded.java)
- [Documentation](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/wiki/Log-brackets-folding)

### `println`
> **Status:** Stable

Replaces `System.out.println` calls with lightweight `println` invocations.

- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/PrintlnTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/PrintlnTestData-folded.java)
- [Documentation](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/wiki/Simplify-System.out.println-to-println)

### `semicolonsCollapse`
> **Status:** Read-only (applies to read-only files only)

Strips trailing semicolons when editing is locked.

- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/SemicolonTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/SemicolonTestData-folded.java)

### `const`
> **Status:** Stable

Shows `static final` declarations as Kotlin-style `const` properties.

- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/ConstTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/ConstTestData-folded.java)

### `finalRemoval`
> **Status:** Stable

Removes the `final` modifier from everything except fields to declutter code.

- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/FinalRemovalTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/FinalRemovalTestData-folded.java)

### `finalEmoji`
> **Status:** Stable

Swaps the `final` keyword for a 🔒 emoji for a playful visual cue.

- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/FinalEmojiTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/FinalEmojiTestData-folded.java)

### `emojify`
> **Status:** Stable

Translates certain keywords and constructs into emoji-enhanced equivalents.

- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/EmojifyTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/EmojifyTestData-folded.java)

## Advanced & Configurable

### `dynamic`
> **Status:** Config-dependent (reads `$user.home/dynamic-ajf2.toml`)

Applies dynamic renaming based on user-provided TOML configuration.

- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/DynamicTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/DynamicTestData-folded.java)
- [Documentation](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/wiki/Dynamic-Folding)

### `pseudoAnnotations`
> **Status:** Stable

Introduces pseudo-annotations such as `@Main` to spin up lightweight entry points.

- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/PseudoAnnotationsMainTestData.java)
- [Test](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/test/com/intellij/advancedExpressionFolding/MainAnnotationCompletionContributorTest.kt)
- [Documentation](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/wiki/PseudoAnnotations)

### `experimental`
> **Status:** Experimental

Collects assorted experimental folds that may change or disappear over time.

- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/examples/data/ExperimentalTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/main/folded/ExperimentalTestData-folded.java)

