//[advanced-expression-folding](../../index.md)/[com.intellij.advancedExpressionFolding.extension](index.md)/[expr](expr.md)

# expr

[main]\
fun [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;PsiElement&gt;.[expr](expr.md)(text: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), vararg children: [Expression](../com.intellij.advancedExpressionFolding.expression/-expression/index.md)?, group: FoldingGroup? = null, foldPrevWhiteSpace: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) = false): [Expression](../com.intellij.advancedExpressionFolding.expression/-expression/index.md)?

fun PsiElement.[expr](expr.md)(text: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), vararg children: [Expression](../com.intellij.advancedExpressionFolding.expression/-expression/index.md)?, group: FoldingGroup? = null, foldPrevWhiteSpace: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) = false, textRange: TextRange = this.textRange): [SimpleExpression](../com.intellij.advancedExpressionFolding.expression.custom/-simple-expression/index.md)?
