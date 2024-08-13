//[advanced-expression-folding](../../../index.md)/[com.intellij.advancedExpressionFolding.extension](../index.md)/[Helper](index.md)

# Helper

[main]\
open class [Helper](index.md)

## Constructors

| | |
|---|---|
| [Helper](-helper.md) | [main]<br>constructor() |

## Functions

| Name | Summary |
|---|---|
| [calculateIfFinal](calculate-if-final.md) | [main]<br>open fun [calculateIfFinal](calculate-if-final.md)(@NotNullelement: @NotNullPsiVariable): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [charAt](char-at.md) | [main]<br>open fun [charAt](char-at.md)(@NotNulldocument: @NotNullDocument, position: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)): [Char](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-char/index.html) |
| [equal](equal.md) | [main]<br>open fun [equal](equal.md)(@Nullablee1: @NullablePsiElement, @Nullablee2: @NullablePsiElement): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [eraseGenerics](erase-generics.md) | [main]<br>@NotNull<br>open fun [eraseGenerics](erase-generics.md)(@NotNullsignature: @NotNull[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)): @NotNull[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) |
| [findAncestorsUntil](find-ancestors-until.md) | [main]<br>open fun &lt;[T](find-ancestors-until.md) : PsiElement?&gt; [findAncestorsUntil](find-ancestors-until.md)(element: PsiElement, untilPredicate: [Predicate](https://docs.oracle.com/javase/8/docs/api/java/util/function/Predicate.html)&lt;PsiElement&gt;): [Stream](https://docs.oracle.com/javase/8/docs/api/java/util/stream/Stream.html)&lt;PsiElement&gt; |
| [findAncestorsUntilClass](find-ancestors-until-class.md) | [main]<br>open fun &lt;[T](find-ancestors-until-class.md) : PsiElement?&gt; [findAncestorsUntilClass](find-ancestors-until-class.md)(element: PsiElement, ancestorClass: [Class](https://docs.oracle.com/javase/8/docs/api/java/lang/Class.html)&lt;[T](find-ancestors-until-class.md)&gt;): [Stream](https://docs.oracle.com/javase/8/docs/api/java/util/stream/Stream.html)&lt;PsiElement&gt; |
| [findChildByTypeHierarchy](find-child-by-type-hierarchy.md) | [main]<br>@[SafeVarargs](https://docs.oracle.com/javase/8/docs/api/java/lang/SafeVarargs.html)<br>open fun &lt;[T](find-child-by-type-hierarchy.md) : PsiElement?&gt; [findChildByTypeHierarchy](find-child-by-type-hierarchy.md)(element: PsiElement, childClass: [Class](https://docs.oracle.com/javase/8/docs/api/java/lang/Class.html)&lt;[T](find-child-by-type-hierarchy.md)&gt;, children: [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;[Class](https://docs.oracle.com/javase/8/docs/api/java/lang/Class.html)&lt;out PsiElement&gt;&gt;): [Optional](https://docs.oracle.com/javase/8/docs/api/java/util/Optional.html)&lt;[T](find-child-by-type-hierarchy.md)&gt; |
| [findChildExpressions](find-child-expressions.md) | [main]<br>open fun [findChildExpressions](find-child-expressions.md)(@NotNullelement: @NotNullPsiElement, @NotNullexpressions: @NotNull[List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)&lt;[Expression](../../com.intellij.advancedExpressionFolding.expression/-expression/index.md)&gt;, @NotNulldocument: @NotNullDocument) |
| [findDot](find-dot.md) | [main]<br>open fun [findDot](find-dot.md)(@NotNulldocument: @NotNullDocument, position: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), i: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), includeNewLines: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [findSameQualifier](find-same-qualifier.md) | [main]<br>@Nullable<br>open fun [findSameQualifier](find-same-qualifier.md)(@NotNullelement: @NotNullPsiElement, @NotNullqualifier: @NotNullPsiElement): @NullablePsiElement |
| [getDocument](get-document.md) | [main]<br>@Nullable<br>open fun [getDocument](get-document.md)(element: PsiElement): @NullableDocument |
| [getSlicePosition](get-slice-position.md) | [main]<br>@Nullable<br>open fun [getSlicePosition](get-slice-position.md)(@NotNullparent: @NotNullPsiElement, @NotNullqualifierExpression: @NotNull[Expression](../../com.intellij.advancedExpressionFolding.expression/-expression/index.md), @NotNulla2b: @NotNullPsiBinaryExpression, @NotNulldocument: @NotNullDocument): @Nullable[NumberLiteral](../../com.intellij.advancedExpressionFolding.expression/-number-literal/index.md) |
| [hasOptionalChainOperations](has-optional-chain-operations.md) | [main]<br>open fun [hasOptionalChainOperations](has-optional-chain-operations.md)(element: PsiMethodCallExpression): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isGetter](is-getter.md) | [main]<br>open fun [isGetter](is-getter.md)(@NotNullname: @NotNull[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)<br>open fun [isGetter](is-getter.md)(@NotNullelement: @NotNullPsiElement, @NotNullexpression: @NotNullPsiMethodCallExpression): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isGetterAux](is-getter-aux.md) | [main]<br>open fun [isGetterAux](is-getter-aux.md)(@Nullablename: @Nullable[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html), @NotNullprefix: @NotNull[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isPureMethodReference](is-pure-method-reference.md) | [main]<br>open fun [isPureMethodReference](is-pure-method-reference.md)(element: PsiMethodCallExpression): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isReferenceToReference](is-reference-to-reference.md) | [main]<br>open fun [isReferenceToReference](is-reference-to-reference.md)(@NullablereferenceExpression: @NullablePsiReferenceExpression, @Nullablereference: @NullablePsiReference): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isSetter](is-setter.md) | [main]<br>open fun [isSetter](is-setter.md)(text: [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isSupportedClass](is-supported-class.md) | [main]<br>open fun [isSupportedClass](is-supported-class.md)(@NotNullelement: @NotNullPsiElement): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [startsWith](starts-with.md) | [main]<br>open fun [startsWith](starts-with.md)(@Nullablestring: @Nullable[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html), @NotNullprefix: @NotNull[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [superscript](superscript.md) | [main]<br>@Nullable<br>open fun [superscript](superscript.md)(str: [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)): @Nullable[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) |
