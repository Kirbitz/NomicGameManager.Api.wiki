//[api](../../../index.md)/[nomic.data.dtos](../index.md)/[RuleDTO](index.md)

# RuleDTO

[jvm]\
interface [RuleDTO](index.md) : Entity&lt;[RuleDTO](index.md)&gt; 

Interface for Rule Table

## Types

| Name | Summary |
|---|---|
| [Companion](-companion/index.md) | [jvm]<br>object [Companion](-companion/index.md) : Entity.Factory&lt;[RuleDTO](index.md)&gt; |

## Functions

| Name | Summary |
|---|---|
| [copy](index.md#-1367681679%2FFunctions%2F-1216412040) | [jvm]<br>abstract fun [copy](index.md#-1367681679%2FFunctions%2F-1216412040)(): [RuleDTO](index.md) |
| [delete](index.md#1585744315%2FFunctions%2F-1216412040) | [jvm]<br>abstract fun [delete](index.md#1585744315%2FFunctions%2F-1216412040)(): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [discardChanges](index.md#-2020748447%2FFunctions%2F-1216412040) | [jvm]<br>abstract fun [discardChanges](index.md#-2020748447%2FFunctions%2F-1216412040)() |
| [equals](index.md#-1739296901%2FFunctions%2F-1216412040) | [jvm]<br>abstract operator override fun [equals](index.md#-1739296901%2FFunctions%2F-1216412040)(other: [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [flushChanges](index.md#-1059296249%2FFunctions%2F-1216412040) | [jvm]<br>abstract fun [flushChanges](index.md#-1059296249%2FFunctions%2F-1216412040)(): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [get](index.md#1251116358%2FFunctions%2F-1216412040) | [jvm]<br>abstract operator fun [get](index.md#1251116358%2FFunctions%2F-1216412040)(name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)): [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)? |
| [hashCode](index.md#-265530613%2FFunctions%2F-1216412040) | [jvm]<br>abstract override fun [hashCode](index.md#-265530613%2FFunctions%2F-1216412040)(): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [set](index.md#267402869%2FFunctions%2F-1216412040) | [jvm]<br>abstract operator fun [set](index.md#267402869%2FFunctions%2F-1216412040)(name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), value: [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?) |
| [toString](index.md#-443696678%2FFunctions%2F-1216412040) | [jvm]<br>abstract override fun [toString](index.md#-443696678%2FFunctions%2F-1216412040)(): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |

## Properties

| Name | Summary |
|---|---|
| [description](description.md) | [jvm]<br>abstract val [description](description.md): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)<br>the clarifying text for the rule |
| [entityClass](index.md#-361794977%2FProperties%2F-1216412040) | [jvm]<br>abstract val [entityClass](index.md#-361794977%2FProperties%2F-1216412040): [KClass](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.reflect/-k-class/index.html)&lt;[RuleDTO](index.md)&gt; |
| [gameId](game-id.md) | [jvm]<br>abstract val [gameId](game-id.md): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [index](--index--.md) | [jvm]<br>abstract val [index](--index--.md): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)<br>the position of the rule within the context of a game |
| [mutable](mutable.md) | [jvm]<br>abstract val [mutable](mutable.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)<br>flag for mutable/immutable rules |
| [properties](index.md#-795754829%2FProperties%2F-1216412040) | [jvm]<br>abstract val [properties](index.md#-795754829%2FProperties%2F-1216412040): [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?&gt; |
| [ruleId](rule-id.md) | [jvm]<br>abstract val [ruleId](rule-id.md): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)<br>the unique if for the rule |
| [title](title.md) | [jvm]<br>abstract val [title](title.md): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)<br>the name of this rule |
