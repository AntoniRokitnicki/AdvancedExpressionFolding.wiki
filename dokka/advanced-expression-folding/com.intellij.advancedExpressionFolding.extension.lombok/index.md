//[advanced-expression-folding](../../index.md)/[com.intellij.advancedExpressionFolding.extension.lombok](index.md)

# Package-level declarations

## Types

| Name | Summary |
|---|---|
| [FieldLevelAnnotation](-field-level-annotation/index.md) | [main]<br>data class [FieldLevelAnnotation](-field-level-annotation/index.md)(val classAnnotation: [LombokFoldingAnnotation](-lombok-folding-annotation/index.md), val field: PsiField, val method: [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;PsiMethod&gt;, val arguments: [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)&gt; = emptyList()) |
| [LombokExt](-lombok-ext/index.md) | [main]<br>object [LombokExt](-lombok-ext/index.md) : [BaseExtension](../com.intellij.advancedExpressionFolding.extension/-base-extension/index.md), [GenericCallback](../com.intellij.advancedExpressionFolding.extension/-generic-callback/index.md)&lt;PsiField, [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[FieldLevelAnnotation](-field-level-annotation/index.md)&gt;&gt; |
| [LombokFoldingAnnotation](-lombok-folding-annotation/index.md) | [main]<br>enum [LombokFoldingAnnotation](-lombok-folding-annotation/index.md) : [Enum](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-enum/index.html)&lt;[LombokFoldingAnnotation](-lombok-folding-annotation/index.md)&gt; |
| [LombokInterfaceFoldingAnnotation](-lombok-interface-folding-annotation/index.md) | [main]<br>enum [LombokInterfaceFoldingAnnotation](-lombok-interface-folding-annotation/index.md) : [Enum](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-enum/index.html)&lt;[LombokInterfaceFoldingAnnotation](-lombok-interface-folding-annotation/index.md)&gt; |
| [LombokMethodExt](-lombok-method-ext/index.md) | [main]<br>object [LombokMethodExt](-lombok-method-ext/index.md) : [GenericCallback](../com.intellij.advancedExpressionFolding.extension/-generic-callback/index.md)&lt;PsiMethod, [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[MethodLevelAnnotation](-method-level-annotation/index.md)&gt;&gt; |
| [MethodLevelAnnotation](-method-level-annotation/index.md) | [main]<br>data class [MethodLevelAnnotation](-method-level-annotation/index.md)(val methodAnnotation: [LombokInterfaceFoldingAnnotation](-lombok-interface-folding-annotation/index.md)) |
| [MethodType](-method-type/index.md) | [main]<br>enum [MethodType](-method-type/index.md) : [Enum](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-enum/index.html)&lt;[MethodType](-method-type/index.md)&gt; |
