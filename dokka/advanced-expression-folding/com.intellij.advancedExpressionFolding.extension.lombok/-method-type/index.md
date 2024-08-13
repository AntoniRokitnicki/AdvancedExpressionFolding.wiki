//[advanced-expression-folding](../../../index.md)/[com.intellij.advancedExpressionFolding.extension.lombok](../index.md)/[MethodType](index.md)

# MethodType

[main]\
enum [MethodType](index.md) : [Enum](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-enum/index.html)&lt;[MethodType](index.md)&gt;

## Entries

| | |
|---|---|
| [GETTER](-g-e-t-t-e-r/index.md) | [main]<br>[GETTER](-g-e-t-t-e-r/index.md) |
| [SETTER](-s-e-t-t-e-r/index.md) | [main]<br>[SETTER](-s-e-t-t-e-r/index.md) |
| [TO_STRING](-t-o_-s-t-r-i-n-g/index.md) | [main]<br>[TO_STRING](-t-o_-s-t-r-i-n-g/index.md) |
| [EQUALS](-e-q-u-a-l-s/index.md) | [main]<br>[EQUALS](-e-q-u-a-l-s/index.md) |
| [HASHCODE](-h-a-s-h-c-o-d-e/index.md) | [main]<br>[HASHCODE](-h-a-s-h-c-o-d-e/index.md) |
| [FINDER](-f-i-n-d-e-r/index.md) | [main]<br>[FINDER](-f-i-n-d-e-r/index.md) |
| [OTHER](-o-t-h-e-r/index.md) | [main]<br>[OTHER](-o-t-h-e-r/index.md) |

## Properties

| Name | Summary |
|---|---|
| [entries](entries.md) | [main]<br>val [entries](entries.md): [EnumEntries](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.enums/-enum-entries/index.html)&lt;[MethodType](index.md)&gt;<br>Returns a representation of an immutable list of all enum entries, in the order they're declared. |
| [name](../../com.intellij.advancedExpressionFolding.extension.methodcall.dynamic/-action/-c-a-n-c-e-l/index.md#-372974862%2FProperties%2F1324163850) | [main]<br>val [name](../../com.intellij.advancedExpressionFolding.extension.methodcall.dynamic/-action/-c-a-n-c-e-l/index.md#-372974862%2FProperties%2F1324163850): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| [ordinal](../../com.intellij.advancedExpressionFolding.extension.methodcall.dynamic/-action/-c-a-n-c-e-l/index.md#-739389684%2FProperties%2F1324163850) | [main]<br>val [ordinal](../../com.intellij.advancedExpressionFolding.extension.methodcall.dynamic/-action/-c-a-n-c-e-l/index.md#-739389684%2FProperties%2F1324163850): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |

## Functions

| Name | Summary |
|---|---|
| [createFieldArgument](create-field-argument.md) | [main]<br>open fun [createFieldArgument](create-field-argument.md)(dirty: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)? |
| [isDirty](is-dirty.md) | [main]<br>open fun [isDirty](is-dirty.md)(method: PsiMethod): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [valueOf](value-of.md) | [main]<br>fun [valueOf](value-of.md)(value: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)): [MethodType](index.md)<br>Returns the enum constant of this type with the specified name. The string must match exactly an identifier used to declare an enum constant in this type. (Extraneous whitespace characters are not permitted.) |
| [values](values.md) | [main]<br>fun [values](values.md)(): [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;[MethodType](index.md)&gt;<br>Returns an array containing the constants of this enum type, in the order they're declared. |
