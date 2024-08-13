//[advanced-expression-folding](../../index.md)/[com.intellij.advancedExpressionFolding.extension](index.md)/[exprHide](expr-hide.md)

# exprHide

[main]\
fun [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;PsiElement&gt;.[exprHide](expr-hide.md)(vararg children: [Expression](../com.intellij.advancedExpressionFolding.expression/-expression/index.md)?, group: FoldingGroup? = null, foldPrevWhiteSpace: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) = false): [Expression](../com.intellij.advancedExpressionFolding.expression/-expression/index.md)?

fun PsiElement?.[exprHide](expr-hide.md)(vararg children: [Expression](../com.intellij.advancedExpressionFolding.expression/-expression/index.md)?, group: FoldingGroup? = null, foldPrevWhiteSpace: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) = false, textRange: TextRange? = this?.textRange): [HideExpression](../com.intellij.advancedExpressionFolding.expression.custom/-hide-expression/index.md)?
