//[advanced-expression-folding](../../../index.md)/[data](../index.md)/[[main]FieldShiftBuilder](index.md)

# FieldShiftBuilder

[main]\
open class [FieldShiftBuilder](index.md)

## Types

| Name | Summary |
|---|---|
| [BuilderFieldShiftBuilder](-builder-field-shift-builder/index.md) | [main]<br>open class [BuilderFieldShiftBuilder](-builder-field-shift-builder/index.md)&lt;[fold](-builder-field-shift-builder/index.md)&gt; |
| [UserData2](-user-data2/index.md) | [main]<br>open class [UserData2](-user-data2/index.md)&lt;[fold](-user-data2/index.md)&gt; |
| [UserDataRecord](-user-data-record/index.md) | [main]<br>class [UserDataRecord](-user-data-record/index.md) : [Record](https://docs.oracle.com/javase/8/docs/api/java/lang/Record.html) |

## Properties

| Name | Summary |
|---|---|
| [child](child.md) | [main]<br>open val [child](child.md): [FieldShiftBuilder](index.md) |
| [userIdentifier](user-identifier.md) | [main]<br>open val [userIdentifier](user-identifier.md): [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) |
| [username](username.md) | [main]<br>open val [username](username.md): [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) |

## Functions

| Name | Summary |
|---|---|
| [builder](builder.md) | [main]<br>open fun [builder](builder.md)(): [FieldShiftBuilder.BuilderFieldShiftBuilder](-builder-field-shift-builder/index.md) |
| [isActive](is-active.md) | [main]<br>open fun [isActive](is-active.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [map](map.md) | [main]<br>open fun [map](map.md)(source: [FieldShiftBuilder.UserData2](-user-data2/index.md), builder: [FieldShiftBuilder.BuilderFieldShiftBuilder](-builder-field-shift-builder/index.md), record: [FieldShiftBuilder.UserDataRecord](-user-data-record/index.md)): [FieldShiftBuilder](index.md) |
| [mapSimple](map-simple.md) | [main]<br>open fun [mapSimple](map-simple.md)(source: [FieldShiftBuilder](index.md)): [FieldShiftBuilder](index.md) |
| [mapUserDataAllFields](map-user-data-all-fields.md) | [main]<br>open fun [mapUserDataAllFields](map-user-data-all-fields.md)(source: [FieldShiftBuilder.UserDataRecord](-user-data-record/index.md)): [FieldShiftBuilder](index.md) |
