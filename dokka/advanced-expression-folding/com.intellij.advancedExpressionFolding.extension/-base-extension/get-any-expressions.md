//[advanced-expression-folding](../../../index.md)/[com.intellij.advancedExpressionFolding.extension](../index.md)/[BaseExtension](index.md)/[getAnyExpressions](get-any-expressions.md)

# getAnyExpressions

[main]\
fun &lt;[T](get-any-expressions.md) : PsiElement?&gt; [getAnyExpressions](get-any-expressions.md)(expressions: [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;[T](get-any-expressions.md)?&gt;?, document: Document? = expressions?.firstOrNull()?.containingFile?.viewProvider?.document): [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[Expression](../../com.intellij.advancedExpressionFolding.expression/-expression/index.md)&gt;
