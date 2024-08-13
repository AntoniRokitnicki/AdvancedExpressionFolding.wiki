//[advanced-expression-folding](../../../index.md)/[data](../index.md)/[NullableAnnotationTestData](index.md)

# NullableAnnotationTestData

[test]\
open class [NullableAnnotationTestData](index.md)

getNullable

createExpression

[testNullableAnnotationTestData](../../com.intellij.advancedExpressionFolding/-folding-test/test-nullable-annotation-test-data.md)

## Constructors

| | |
|---|---|
| [NullableAnnotationTestData](-nullable-annotation-test-data.md) | [test]<br>constructor() |

## Types

| Name | Summary |
|---|---|
| [FieldFoldingAnnotation](-field-folding-annotation/index.md) | [test]<br>enum [FieldFoldingAnnotation](-field-folding-annotation/index.md) |
| [LombokFieldLevelIntegration](-lombok-field-level-integration/index.md) | [test]<br>open inner class [LombokFieldLevelIntegration](-lombok-field-level-integration/index.md) |
| [LombokFieldLevelNotPrivateIntegration](-lombok-field-level-not-private-integration/index.md) | [test]<br>open inner class [LombokFieldLevelNotPrivateIntegration](-lombok-field-level-not-private-integration/index.md) |
| [UserDataRecord](-user-data-record/index.md) | [test]<br>class [UserDataRecord](-user-data-record/index.md) : [Record](https://docs.oracle.com/javase/8/docs/api/java/lang/Record.html) |

## Properties

| Name | Summary |
|---|---|
| [data](data.md) | [test]<br>@NotNull<br>open var [data](data.md): @NotNull[NullableAnnotationTestData](index.md) |
| [string](string.md) | [test]<br>@Nullable<br>open var [string](string.md): @Nullable[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) |

## Functions

| Name | Summary |
|---|---|
| [getStringNotNull](get-string-not-null.md) | [test]<br>@NotNull<br>open fun [getStringNotNull](get-string-not-null.md)(): @NotNull[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) |
| [getStringNotNull2](get-string-not-null2.md) | [test]<br>@[Nonnull](https://docs.oracle.com/javase/8/docs/api/javax/annotation/Nonnull.html)<br>open fun [getStringNotNull2](get-string-not-null2.md)(): [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) |
| [getStringNull](get-string-null.md) | [test]<br>@Nullable<br>open fun [getStringNull](get-string-null.md)(): @Nullable[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) |
| [isOk](is-ok.md) | [test]<br>open fun [isOk](is-ok.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [select](select.md) | [test]<br>open fun [select](select.md)(@Nullableelement: @Nullable[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html), i: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), @NotNullo: @NotNull[Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html), @[Nonnull](https://docs.oracle.com/javase/8/docs/api/javax/annotation/Nonnull.html)date: [LocalDate](https://docs.oracle.com/javase/8/docs/api/java/time/LocalDate.html)) |
| [setOk](set-ok.md) | [test]<br>open fun [setOk](set-ok.md)(ok: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)) |
