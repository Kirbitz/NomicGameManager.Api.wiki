//[api](../../index.md)/[nomic.domain.entities](index.md)

# Package-level declarations

## Types

| Name | Summary |
|---|---|
| [AmendmentModel](-amendment-model/index.md) | [jvm]<br>data class [AmendmentModel](-amendment-model/index.md)(val amendId: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)?, val index: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)?, val description: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)?, val title: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)?, val active: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)?) |
| [RulesAmendmentsModel](-rules-amendments-model/index.md) | [jvm]<br>data class [RulesAmendmentsModel](-rules-amendments-model/index.md)(val ruleId: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)? = null, val index: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)? = null, val title: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)? = null, val description: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)? = null, val mutable: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)? = null, var amendments: [MutableList](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-mutable-list/index.html)&lt;[AmendmentModel](-amendment-model/index.md)&gt;? = mutableListOf()) |
