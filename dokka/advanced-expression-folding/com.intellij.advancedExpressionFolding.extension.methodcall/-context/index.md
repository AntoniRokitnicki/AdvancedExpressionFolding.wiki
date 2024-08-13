//[advanced-expression-folding](../../../index.md)/[com.intellij.advancedExpressionFolding.extension.methodcall](../index.md)/[Context](index.md)

# Context

[main]\
data class [Context](index.md)(val methodName: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), val className: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), val qualifierExpression: [Expression](../../com.intellij.advancedExpressionFolding.expression/-expression/index.md), val method: PsiMethod, val document: Document, val identifier: PsiElement, var argumentExpressions: [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[Expression](../../com.intellij.advancedExpressionFolding.expression/-expression/index.md)&gt; = emptyList())

## Constructors

| | |
|---|---|
| [Context](-context.md) | [main]<br>constructor(methodName: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), className: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), qualifierExpression: [Expression](../../com.intellij.advancedExpressionFolding.expression/-expression/index.md), method: PsiMethod, document: Document, identifier: PsiElement, argumentExpressions: [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[Expression](../../com.intellij.advancedExpressionFolding.expression/-expression/index.md)&gt; = emptyList()) |

## Properties

| Name | Summary |
|---|---|
| [argumentExpressions](argument-expressions.md) | [main]<br>var [argumentExpressions](argument-expressions.md): [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[Expression](../../com.intellij.advancedExpressionFolding.expression/-expression/index.md)&gt; |
| [className](class-name.md) | [main]<br>val [className](class-name.md): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| [document](document.md) | [main]<br>val [document](document.md): Document |
| [identifier](identifier.md) | [main]<br>val [identifier](identifier.md): PsiElement |
| [method](method.md) | [main]<br>val [method](method.md): PsiMethod |
| [methodName](method-name.md) | [main]<br>val [methodName](method-name.md): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| [qualifierExpression](qualifier-expression.md) | [main]<br>val [qualifierExpression](qualifier-expression.md): [Expression](../../com.intellij.advancedExpressionFolding.expression/-expression/index.md) |

## Functions

| Name | Summary |
|---|---|
| [getOperands](get-operands.md) | [main]<br>fun [getOperands](get-operands.md)(): [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[Expression](../../com.intellij.advancedExpressionFolding.expression/-expression/index.md)&gt; |
| [getOperandsArray](get-operands-array.md) | [main]<br>fun [getOperandsArray](get-operands-array.md)(): [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;[Expression](../../com.intellij.advancedExpressionFolding.expression/-expression/index.md)&gt; |
