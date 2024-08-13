//[advanced-expression-folding](../../../index.md)/[com.intellij.advancedExpressionFolding.extension](../index.md)/[GenericCallback](index.md)

# GenericCallback

interface [GenericCallback](index.md)&lt;[CallbackOnType](index.md) : PsiElement, [CallbackReturn](index.md)&gt;

#### Inheritors

| |
|---|
| [LombokExt](../../com.intellij.advancedExpressionFolding.extension.lombok/-lombok-ext/index.md) |
| [LombokMethodExt](../../com.intellij.advancedExpressionFolding.extension.lombok/-lombok-method-ext/index.md) |

## Properties

| Name | Summary |
|---|---|
| [callback](callback.md) | [main]<br>open var [CallbackOnType](index.md).[callback](callback.md): () -&gt; [CallbackReturn](index.md)? |
| [callbackKey](callback-key.md) | [main]<br>abstract val [callbackKey](callback-key.md): Key&lt;() -&gt; [CallbackReturn](index.md)&gt; |

## Functions

| Name | Summary |
|---|---|
| [initCallback](init-callback.md) | [main]<br>open fun [initCallback](init-callback.md)(field: [CallbackOnType](index.md), annotations: [CallbackReturn](index.md)) |
