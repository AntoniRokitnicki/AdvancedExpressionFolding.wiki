//[advanced-expression-folding](../../index.md)/[com.intellij.advancedExpressionFolding.diff](index.md)

# Package-level declarations

## Types

| Name | Summary |
|---|---|
| [FoldingDescriptorEx](-folding-descriptor-ex/index.md) | [main]<br>@[JvmRecord](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-record/index.html)<br>data class [FoldingDescriptorEx](-folding-descriptor-ex/index.md)(val id: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), val text: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), val placeholder: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)?, val range: [Range](-range/index.md), val group: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)?, val groupReference: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)) : [Record](https://docs.oracle.com/javase/8/docs/api/java/lang/Record.html) |
| [FoldingDescriptorExWrapper](-folding-descriptor-ex-wrapper/index.md) | [main]<br>@[JvmRecord](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-record/index.html)<br>data class [FoldingDescriptorExWrapper](-folding-descriptor-ex-wrapper/index.md)(val size: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), val list: [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[FoldingDescriptorEx](-folding-descriptor-ex/index.md)&gt;) : [Record](https://docs.oracle.com/javase/8/docs/api/java/lang/Record.html) |
| [FoldingTemporaryEditor](-folding-temporary-editor/index.md) | [main]<br>object [FoldingTemporaryEditor](-folding-temporary-editor/index.md) |
| [FoldTagsParser](-fold-tags-parser/index.md) | [main]<br>object [FoldTagsParser](-fold-tags-parser/index.md) |
| [Range](-range/index.md) | [main]<br>@[JvmRecord](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-record/index.html)<br>data class [Range](-range/index.md)(val start: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), val end: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), val size: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)) : [Record](https://docs.oracle.com/javase/8/docs/api/java/lang/Record.html) |
