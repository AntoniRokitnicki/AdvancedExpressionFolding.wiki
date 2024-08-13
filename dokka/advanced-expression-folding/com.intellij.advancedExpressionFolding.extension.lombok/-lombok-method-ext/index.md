//[advanced-expression-folding](../../../index.md)/[com.intellij.advancedExpressionFolding.extension.lombok](../index.md)/[LombokMethodExt](index.md)

# LombokMethodExt

[main]\
object [LombokMethodExt](index.md) : [GenericCallback](../../com.intellij.advancedExpressionFolding.extension/-generic-callback/index.md)&lt;PsiMethod, [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[MethodLevelAnnotation](../-method-level-annotation/index.md)&gt;&gt;

## Properties

| Name | Summary |
|---|---|
| [callback](index.md#-1812311975%2FProperties%2F1324163850) | [main]<br>open var PsiMethod.[callback](index.md#-1812311975%2FProperties%2F1324163850): () -&gt; [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[MethodLevelAnnotation](../-method-level-annotation/index.md)&gt;? |
| [callbackKey](callback-key.md) | [main]<br>open override val [callbackKey](callback-key.md): Key&lt;() -&gt; [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[MethodLevelAnnotation](../-method-level-annotation/index.md)&gt;&gt; |

## Functions

| Name | Summary |
|---|---|
| [addInterfaceAnnotations](add-interface-annotations.md) | [main]<br>fun PsiMethod.[addInterfaceAnnotations](add-interface-annotations.md)(methodLevelAnnotations: [MethodLevelAnnotation](../-method-level-annotation/index.md), id: PsiIdentifier, list: [MutableList](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-mutable-list/index.html)&lt;[Expression](../../com.intellij.advancedExpressionFolding.expression/-expression/index.md)?&gt;) |
| [initCallback](index.md#-1525783388%2FFunctions%2F1324163850) | [main]<br>open fun [initCallback](index.md#-1525783388%2FFunctions%2F1324163850)(field: PsiMethod, annotations: [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[MethodLevelAnnotation](../-method-level-annotation/index.md)&gt;) |
| [interfaceSupport](interface-support.md) | [main]<br>fun PsiClass.[interfaceSupport](interface-support.md)(): [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[PsiClassExt.ClassLevelAnnotation](../../com.intellij.advancedExpressionFolding.extension/-psi-class-ext/-class-level-annotation/index.md)&gt;? |
| [isFinder](is-finder.md) | [main]<br>fun PsiMethod.[isFinder](is-finder.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
