//[advanced-expression-folding](../../../index.md)/[com.intellij.advancedExpressionFolding.extension.lombok](../index.md)/[FieldLevelAnnotation](index.md)

# FieldLevelAnnotation

[main]\
data class [FieldLevelAnnotation](index.md)(val classAnnotation: [LombokFoldingAnnotation](../-lombok-folding-annotation/index.md), val field: PsiField, val method: [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;PsiMethod&gt;, val arguments: [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)&gt; = emptyList())

## Constructors

| | |
|---|---|
| [FieldLevelAnnotation](-field-level-annotation.md) | [main]<br>constructor(classAnnotation: [LombokFoldingAnnotation](../-lombok-folding-annotation/index.md), field: PsiField, method: [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;PsiMethod&gt;, arguments: [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)&gt; = emptyList()) |

## Properties

| Name | Summary |
|---|---|
| [arguments](arguments.md) | [main]<br>val [arguments](arguments.md): [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)&gt; |
| [classAnnotation](class-annotation.md) | [main]<br>val [classAnnotation](class-annotation.md): [LombokFoldingAnnotation](../-lombok-folding-annotation/index.md) |
| [field](field.md) | [main]<br>val [field](field.md): PsiField |
| [method](method.md) | [main]<br>val [method](method.md): [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;PsiMethod&gt; |
