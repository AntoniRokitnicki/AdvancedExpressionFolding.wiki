//[advanced-expression-folding](../../../index.md)/[data](../index.md)/[FieldShiftFields](index.md)

# FieldShiftFields

[testData]\
open class [FieldShiftFields](index.md)

## Constructors

| | |
|---|---|
| [FieldShiftFields](-field-shift-fields.md) | [testData]<br>constructor()constructor(username: [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html), active: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html), userIdentifier: [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html), child: [FieldShiftFields](index.md)) |

## Types

| Name | Summary |
|---|---|
| [UserData2](-user-data2/index.md) | [testData]<br>open class [UserData2](-user-data2/index.md)&lt;[fold](-user-data2/index.md)&gt; |
| [UserDataRecord](-user-data-record/index.md) | [testData]<br>class [UserDataRecord](-user-data-record/index.md) : [Record](https://docs.oracle.com/javase/8/docs/api/java/lang/Record.html) |

## Properties

| Name | Summary |
|---|---|
| [active](active.md) | [testData]<br>open var [active](active.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [child](child.md) | [testData]<br>open var [child](child.md): [FieldShiftFields](index.md) |
| [userIdentifier](user-identifier.md) | [testData]<br>open var [userIdentifier](user-identifier.md): [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) |
| [username](username.md) | [testData]<br>open var [username](username.md): [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) |

## Functions

| Name | Summary |
|---|---|
| [getChild](get-child.md) | [testData]<br>open fun [getChild](get-child.md)(): [FieldShiftFields](index.md) |
| [getUserIdentifier](get-user-identifier.md) | [testData]<br>open fun [getUserIdentifier](get-user-identifier.md)(): [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) |
| [getUsername](get-username.md) | [testData]<br>open fun [getUsername](get-username.md)(): [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) |
| [isActive](is-active.md) | [testData]<br>open fun [isActive](is-active.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [mapFields](map-fields.md) | [testData]<br>open fun [mapFields](map-fields.md)(source: [FieldShiftFields.UserData2](-user-data2/index.md), fields: [FieldShiftFields](index.md), record: [FieldShiftFields.UserDataRecord](-user-data-record/index.md)): [FieldShiftFields](index.md) |
| [mapGetters](map-getters.md) | [testData]<br>open fun [mapGetters](map-getters.md)(source: [FieldShiftFields.UserData2](-user-data2/index.md), getters: [FieldShiftFields](index.md), record: [FieldShiftFields.UserDataRecord](-user-data-record/index.md)): [FieldShiftFields](index.md) |
| [mapPojo](map-pojo.md) | [testData]<br>open fun [mapPojo](map-pojo.md)(source: [FieldShiftFields](index.md)): [FieldShiftFields](index.md) |
| [mapPojoChain](map-pojo-chain.md) | [testData]<br>open fun [mapPojoChain](map-pojo-chain.md)(source: [FieldShiftFields](index.md)): [FieldShiftFields](index.md) |
| [mapRecordByFields](map-record-by-fields.md) | [testData]<br>open fun [mapRecordByFields](map-record-by-fields.md)(source: [FieldShiftFields.UserDataRecord](-user-data-record/index.md)): [FieldShiftFields](index.md) |
| [mapRecordByGetters](map-record-by-getters.md) | [testData]<br>open fun [mapRecordByGetters](map-record-by-getters.md)(source: [FieldShiftFields.UserDataRecord](-user-data-record/index.md)): [FieldShiftFields](index.md) |
