# Advanced Expression Folding Options

## getSetExpressionsCollapse
### Getters and setters as properties
Collapses getter and setter expressions into property-like syntax.
- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/examples/data/GetterSetterTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/folded/GetterSetterTestData-folded.java)

## varExpressionsCollapse
### Variable declarations (var/val)
Collapses variable declarations into more concise forms.
- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/examples/data/VarTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/folded/VarTestData-folded.java)

## compactControlFlowSyntaxCollapse
### Compact control flow condition syntax (Golang ifs)
Applies a more compact syntax for control flow conditions, similar to Golang's if statements.
- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/examples/data/CompactControlFlowTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/folded/CompactControlFlowTestData-folded.java)

## getExpressionsCollapse
### List.get, List.set, Map.get and Map.put expressions, array and list literals
Simplifies list and map access and modification expressions, as well as array and list literals.
- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/examples/data/GetSetPutTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/folded/GetSetPutTestData-folded.java)

## concatenationExpressionsCollapse
### StringBuilder.append and Collection.add/remove expressions, interpolated Strings and Stream expressions
Collapses various string and collection operations into more readable forms.
- [StringBuilder Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/examples/data/StringBuilderTestData.java)
- [StringBuilder Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/folded/StringBuilderTestData-folded.java)
- [Interpolated String Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/examples/data/InterpolatedStringTestData.java)
- [Interpolated String Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/folded/InterpolatedStringTestData-folded.java)
- [Append Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/examples/data/AppendSetterInterpolatedStringTestData.java)
- [Append Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/folded/AppendSetterInterpolatedStringTestData-folded.java)
- [Concatenation Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/examples/data/ConcatenationTestData.java)
- [Concatenation Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/folded/ConcatenationTestData-folded.java)

## slicingExpressionsCollapse
### List.subList and String.substring expressions
Simplifies list and string slicing operations.
- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/examples/data/SliceTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/folded/SliceTestData-folded.java)

## comparingExpressionsCollapse
### Object.equals and Comparable.compareTo expressions
Collapses equality and comparison operations into more readable forms.
- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/examples/data/EqualsCompareTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/folded/EqualsCompareTestData-folded.java)

## comparingLocalDatesCollapse
### Java.time isBefore/isAfter expressions
Simplifies date comparison operations.
- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/examples/data/LocalDateTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/folded/LocalDateTestData-folded.java)

## localDateLiteralCollapse
### LocalDate.of literals (e.g. 2018-02-12)
Collapses LocalDate creation into a more readable format.
- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/examples/data/LocalDateLiteralTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/folded/LocalDateLiteralTestData-folded.java)

## localDateLiteralPostfixCollapse
### Postfix LocalDate literals (e.g. 2018Y-02M-12D)
Allows for a postfix notation for LocalDate literals.
- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/examples/data/LocalDateLiteralPostfixTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/folded/LocalDateLiteralPostfixTestData-folded.java)

## castExpressionsCollapse
### Type cast expressions
Simplifies type casting operations.
- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/examples/data/TypeCastTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/folded/TypeCastTestData-folded.java)

## rangeExpressionsCollapse
### For loops, range expressions
Collapses for loops and range expressions into more concise forms.
- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/examples/data/ForRangeTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/folded/ForRangeTestData-folded.java)

## checkExpressionsCollapse
### Null-safe calls
Simplifies null-safe call operations.
- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/examples/data/ElvisTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/folded/ElvisTestData-folded.java)

## ifNullSafe
### Extended null-safe ifs
Provides extended null-safe if operations.
- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/examples/data/IfNullSafeData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/folded/IfNullSafeData-folded.java)
- [Documentation](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/wiki/Extended-null-safe-ifs)

## kotlinQuickReturn
### Kotlin quick return
Implements a quick return syntax similar to Kotlin.
- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/examples/data/LetReturnIt.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/folded/LetReturnIt-folded.java)

## assertsCollapse
### Asserts
Simplifies assert statements.
- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/examples/data/AssertTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/folded/AssertTestData-folded.java)

## optional
### Display optional as Kotlin null-safe
Represents Java Optional types using Kotlin-style null-safe syntax.
- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/examples/data/OptionalTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/folded/OptionalTestData-folded.java)

## streamSpread
### Display stream operations as Groovy's spread operator
Represents Java stream operations using Groovy-style spread operator syntax.
- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/examples/data/SpreadTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/folded/SpreadTestData-folded.java)

## lombok
### Display Java bean as Lombok
Represents Java beans using Lombok-style annotations.
- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/examples/data/LombokTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/folded/LombokTestData-folded.java)
- [Documentation](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/wiki/lombok)

## logFolding
### Log folding
Applies folding to log statements.
- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/examples/data/LogBrackets.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/folded/LogBrackets-folded.java)
- [Documentation](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/wiki/Log-brackets-folding)

## fieldShift (continued)
- [Setters Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/folded/FieldShiftSetters-folded.java)
- [Fields Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/examples/data/FieldShiftFields.java)
- [Fields Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/folded/FieldShiftFields-folded.java)
- [Documentation](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/wiki/FieldShift)

## destructuring
### Destructuring assignment for array & list
Implements destructuring assignments for arrays and lists.
- [Array Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/examples/data/DestructuringAssignmentArrayTestData.java)
- [Array Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/folded/DestructuringAssignmentArrayTestData-folded.java)
- [List Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/examples/data/DestructuringAssignmentListTestData.java)
- [List Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/folded/DestructuringAssignmentListTestData-folded.java)
- [Documentation](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/wiki/Destructuring-assignment)

## println
### Simplify System.out.println to println
Simplifies System.out.println calls to just println.
- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/examples/data/PrintlnTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/folded/PrintlnTestData-folded.java)
- [Documentation](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/wiki/Simplify-System.out.println-to-println)

## controlFlowSingleStatementCodeBlockCollapse
### Control flow single-statement code block braces (read-only files)
Simplifies single-statement code blocks in control flow statements for read-only files.
- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/examples/data/ControlFlowSingleStatementTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/folded/ControlFlowSingleStatementTestData-folded.java)

## controlFlowMultiStatementCodeBlockCollapse
### Control flow multi-statement code block braces (read-only files, deprecated)
Simplifies multi-statement code blocks in control flow statements for read-only files (deprecated).
- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/examples/data/ControlFlowMultiStatementTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/folded/ControlFlowMultiStatementTestData-folded.java)

## semicolonsCollapse
### Semicolons (read-only files)
Removes semicolons in read-only files.
- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/examples/data/SemicolonTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/folded/SemicolonTestData-folded.java)

## testDataFoldingDiff
### Folding of testData in diff
Applies folding to test data in diff views.
- [Documentation](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/wiki/Folding-of-testData-in-diff)

## const
### Simplify * static final to const
Represents static final fields as constants.
- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/examples/data/ConstTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/folded/ConstTestData-folded.java)

## nullable
### Simplify @NotNull to Type!! and @Nullable to Type
Represents @NotNull and @Nullable annotations using Kotlin-style syntax.
- [Annotations Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/examples/data/NullableAnnotationTestData.java)
- [Annotations Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/folded/NullableAnnotationTestData-folded.java)
- [checkNotNull Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/examples/data/NullableAnnotationCheckNotNullTestData.java)
- [checkNotNull Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/folded/NullableAnnotationCheckNotNullTestData-folded.java)
- [Documentation](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/wiki/nullable)

## finalRemoval
### Remove the 'final' modifier from all elements except fields
Removes the 'final' modifier from all elements except fields.
- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/examples/data/FinalRemovalTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/folded/FinalRemovalTestData-folded.java)

## finalEmoji
### Replace the 'final' modifier with 🔒
Replaces the 'final' modifier with a lock emoji.
- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/examples/data/FinalEmojiTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/folded/FinalEmojiTestData-folded.java)

## lombokDirtyOff
### Don't fold lombok dirty getters/setters
Prevents folding of Lombok-generated getters and setters that have been modified.
- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/examples/data/LombokDirtyOffTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/folded/LombokDirtyOffTestData-folded.java)

## expressionFunc
### Single-Expression Function
Simplifies single-expression functions.
- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/examples/data/ExpressionFuncTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/folded/ExpressionFuncTestData-folded.java)

## dynamic
### Dynamic names for methods based on $user.home/dynamic-ajf2.toml
Applies dynamic naming to methods based on a configuration file.
- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/examples/data/DynamicTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/folded/DynamicTestData-folded.java)

## arithmeticExpressions
### BigDecimal, BigInteger and Math
Simplifies operations involving BigDecimal, BigInteger, and Math functions.
- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/examples/data/ArithmeticExpressionsTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/folded/ArithmeticExpressionsTestData-folded.java)

## emojify
### Emojify code
Replaces certain code elements with emojis.
- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/examples/data/EmojifyTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/folded/EmojifyTestData-folded.java)

## interfaceExtensionProperties
### Converts traditional getter and setter methods in interfaces into extension properties
Applies conversions to interface extension properties.
- [Example](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/examples/data/InterfaceExtensionPropertiesTestData.java)
- [Folded](https://github.com/AntoniRokitnicki/AdvancedExpressionFolding/blob/master/folded/InterfaceExtensionPropertiesTestData-folded.java)