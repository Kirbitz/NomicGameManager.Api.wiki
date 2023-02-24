//[api](../../../index.md)/[nomic.data.dtos](../index.md)/[AmendmentDTO](index.md)

# AmendmentDTO

[jvm]\
interface [AmendmentDTO](index.md) : Entity&lt;[AmendmentDTO](index.md)&gt; 

Interface for Amendment Table

## Types

| Name | Summary |
|---|---|
| [Companion](-companion/index.md) | [jvm]<br>object [Companion](-companion/index.md) : Entity.Factory&lt;[AmendmentDTO](index.md)&gt; |

## Functions

| Name | Summary |
|---|---|
| [copy](../-rule-d-t-o/index.md#-1367681679%2FFunctions%2F-1216412040) | [jvm]<br>abstract fun [copy](../-rule-d-t-o/index.md#-1367681679%2FFunctions%2F-1216412040)(): [AmendmentDTO](index.md) |
| [delete](../-rule-d-t-o/index.md#1585744315%2FFunctions%2F-1216412040) | [jvm]<br>abstract fun [delete](../-rule-d-t-o/index.md#1585744315%2FFunctions%2F-1216412040)(): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [discardChanges](../-rule-d-t-o/index.md#-2020748447%2FFunctions%2F-1216412040) | [jvm]<br>abstract fun [discardChanges](../-rule-d-t-o/index.md#-2020748447%2FFunctions%2F-1216412040)() |
| [equals](../-rule-d-t-o/index.md#-1739296901%2FFunctions%2F-1216412040) | [jvm]<br>abstract operator override fun [equals](../-rule-d-t-o/index.md#-1739296901%2FFunctions%2F-1216412040)(other: [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [flushChanges](../-rule-d-t-o/index.md#-1059296249%2FFunctions%2F-1216412040) | [jvm]<br>abstract fun [flushChanges](../-rule-d-t-o/index.md#-1059296249%2FFunctions%2F-1216412040)(): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [get](../-rule-d-t-o/index.md#1251116358%2FFunctions%2F-1216412040) | [jvm]<br>abstract operator fun [get](../-rule-d-t-o/index.md#1251116358%2FFunctions%2F-1216412040)(name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)): [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)? |
| [hashCode](../-rule-d-t-o/index.md#-265530613%2FFunctions%2F-1216412040) | [jvm]<br>abstract override fun [hashCode](../-rule-d-t-o/index.md#-265530613%2FFunctions%2F-1216412040)(): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [set](../-rule-d-t-o/index.md#267402869%2FFunctions%2F-1216412040) | [jvm]<br>abstract operator fun [set](../-rule-d-t-o/index.md#267402869%2FFunctions%2F-1216412040)(name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), value: [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?) |
| [toString](../-rule-d-t-o/index.md#-443696678%2FFunctions%2F-1216412040) | [jvm]<br>abstract override fun [toString](../-rule-d-t-o/index.md#-443696678%2FFunctions%2F-1216412040)(): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |

## Properties

| Name | Summary |
|---|---|
| [active](active.md) | [jvm]<br>abstract val [active](active.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)<br>flag for whether an amendment is still in effect |
| [amendId](amend-id.md) | [jvm]<br>abstract val [amendId](amend-id.md): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)<br>the primary key for an amendment |
| [description](description.md) | [jvm]<br>abstract val [description](description.md): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)<br>the context of an amendment |
| [entityClass](../-rule-d-t-o/index.md#-361794977%2FProperties%2F-1216412040) | [jvm]<br>abstract val [entityClass](../-rule-d-t-o/index.md#-361794977%2FProperties%2F-1216412040): [KClass](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.reflect/-k-class/index.html)&lt;[AmendmentDTO](index.md)&gt; |
| [index](--index--.md) | [jvm]<br>abstract val [index](--index--.md): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)<br>the position of an amendment under a rule |
| [properties](../-rule-d-t-o/index.md#-795754829%2FProperties%2F-1216412040) | [jvm]<br>abstract val [properties](../-rule-d-t-o/index.md#-795754829%2FProperties%2F-1216412040): [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?&gt; |
| [ruleId](rule-id.md) | [jvm]<br>abstract val [ruleId](rule-id.md): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)<br>the foreign key back to a rule |
| [title](title.md) | [jvm]<br>abstract val [title](title.md): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)<br>what an amendment is called |
