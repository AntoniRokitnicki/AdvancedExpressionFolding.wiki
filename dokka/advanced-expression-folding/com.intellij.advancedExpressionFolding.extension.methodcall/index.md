//[advanced-expression-folding](../../index.md)/[com.intellij.advancedExpressionFolding.extension.methodcall](index.md)

# Package-level declarations

## Types

| Name | Summary |
|---|---|
| [AbstractMethodCall](-abstract-method-call/index.md) | [main]<br>abstract class [AbstractMethodCall](-abstract-method-call/index.md) : [BaseExtension](../com.intellij.advancedExpressionFolding.extension/-base-extension/index.md) |
| [ClassName](-class-name/index.md) | [main]<br>typealias [ClassName](-class-name/index.md) = [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| [Context](-context/index.md) | [main]<br>data class [Context](-context/index.md)(val methodName: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), val className: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), val qualifierExpression: [Expression](../com.intellij.advancedExpressionFolding.expression/-expression/index.md), val method: PsiMethod, val document: Document, val identifier: PsiElement, var argumentExpressions: [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[Expression](../com.intellij.advancedExpressionFolding.expression/-expression/index.md)&gt; = emptyList()) |
| [MethodCallExpressionExt](-method-call-expression-ext/index.md) | [main]<br>open class [MethodCallExpressionExt](-method-call-expression-ext/index.md) |
| [MethodCallFactory](-method-call-factory/index.md) | [main]<br>object [MethodCallFactory](-method-call-factory/index.md) : [BaseExtension](../com.intellij.advancedExpressionFolding.extension/-base-extension/index.md) |
| [MethodName](-method-name/index.md) | [main]<br>typealias [MethodName](-method-name/index.md) = [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
