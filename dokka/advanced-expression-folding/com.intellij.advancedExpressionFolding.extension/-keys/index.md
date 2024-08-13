//[advanced-expression-folding](../../../index.md)/[com.intellij.advancedExpressionFolding.extension](../index.md)/[Keys](index.md)

# Keys

[main]\
object [Keys](index.md)

## Types

| Name | Summary |
|---|---|
| [FieldMetaData](-field-meta-data/index.md) | [main]<br>data class [FieldMetaData](-field-meta-data/index.md)(var getter: PsiMethod? = null, var setter: PsiMethod? = null) |

## Properties

| Name | Summary |
|---|---|
| [BUILDER](-b-u-i-l-d-e-r.md) | [main]<br>val [BUILDER](-b-u-i-l-d-e-r.md): Key&lt;[Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)&gt; |
| [CLASS_TYPE_KEY](-c-l-a-s-s_-t-y-p-e_-k-e-y.md) | [main]<br>val [CLASS_TYPE_KEY](-c-l-a-s-s_-t-y-p-e_-k-e-y.md): Key&lt;[PsiClassExt.ClassType](../-psi-class-ext/-class-type/index.md)&gt; |
| [FIELD_KEY](-f-i-e-l-d_-k-e-y.md) | [main]<br>val [FIELD_KEY](-f-i-e-l-d_-k-e-y.md): Key&lt;PsiField&gt; |
| [FIELD_META_DATA_KEY](-f-i-e-l-d_-m-e-t-a_-d-a-t-a_-k-e-y.md) | [main]<br>val [FIELD_META_DATA_KEY](-f-i-e-l-d_-m-e-t-a_-d-a-t-a_-k-e-y.md): Key&lt;[Keys.FieldMetaData](-field-meta-data/index.md)&gt; |
| [FULL_CACHE](-f-u-l-l_-c-a-c-h-e.md) | [main]<br>val [FULL_CACHE](-f-u-l-l_-c-a-c-h-e.md): Key&lt;[Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;FoldingDescriptor&gt;&gt; |
| [IGNORED](-i-g-n-o-r-e-d.md) | [main]<br>val [IGNORED](-i-g-n-o-r-e-d.md): Key&lt;[Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)&gt; |

## Functions

| Name | Summary |
|---|---|
| [clearAll](clear-all.md) | [main]<br>fun [clearAll](clear-all.md)(psiElement: PsiElement) |
| [clearAllOnExpire](clear-all-on-expire.md) | [main]<br>fun [clearAllOnExpire](clear-all-on-expire.md)(psiElement: PsiElement) |
| [getKey](get-key.md) | [main]<br>fun [getKey](get-key.md)(synthetic: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)): Key&lt;[Expression](../../com.intellij.advancedExpressionFolding.expression/-expression/index.md)&gt; |
| [getKeyOld](get-key-old.md) | [main]<br>fun [getKeyOld](get-key-old.md)(synthetic: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)): Key&lt;CachedValue&lt;[Expression](../../com.intellij.advancedExpressionFolding.expression/-expression/index.md)&gt;&gt; |
| [getVersionKey](get-version-key.md) | [main]<br>fun [getVersionKey](get-version-key.md)(synthetic: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)): Key&lt;[Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)&gt; |
| [isOn](is-on.md) | [main]<br>fun Key&lt;[Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)&gt;.[isOn](is-on.md)(element: PsiElement): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [turnOn](turn-on.md) | [main]<br>fun Key&lt;[Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)&gt;.[turnOn](turn-on.md)(element: PsiElement) |
