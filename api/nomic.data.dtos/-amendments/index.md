//[api](../../../index.md)/[nomic.data.dtos](../index.md)/[Amendments](index.md)

# Amendments

[jvm]\
object [Amendments](index.md) : Table&lt;[AmendmentDTO](../-amendment-d-t-o/index.md)&gt;

## Functions

| Name | Summary |
|---|---|
| [aliased](../-rules/index.md#1316499710%2FFunctions%2F-1216412040) | [jvm]<br>open override fun [aliased](../-rules/index.md#1316499710%2FFunctions%2F-1216412040)(alias: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)): Table&lt;[AmendmentDTO](../-amendment-d-t-o/index.md)&gt; |
| [asExpression](../-rules/index.md#-1780546710%2FFunctions%2F-1216412040) | [jvm]<br>fun [asExpression](../-rules/index.md#-1780546710%2FFunctions%2F-1216412040)(): TableExpression |
| [bindTo](index.md#-37149428%2FFunctions%2F-1216412040) | [jvm]<br>inline fun &lt;[C](index.md#-37149428%2FFunctions%2F-1216412040) : [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)&gt; Column&lt;[C](index.md#-37149428%2FFunctions%2F-1216412040)&gt;.[bindTo](index.md#-37149428%2FFunctions%2F-1216412040)(selector: ([AmendmentDTO](../-amendment-d-t-o/index.md)) -&gt; [C](index.md#-37149428%2FFunctions%2F-1216412040)?): Column&lt;[C](index.md#-37149428%2FFunctions%2F-1216412040)&gt; |
| [createEntity](../-rules/index.md#-1519680417%2FFunctions%2F-1216412040) | [jvm]<br>fun [createEntity](../-rules/index.md#-1519680417%2FFunctions%2F-1216412040)(row: QueryRowSet, withReferences: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)): [AmendmentDTO](../-amendment-d-t-o/index.md) |
| [equals](../-rules/index.md#49267181%2FFunctions%2F-1216412040) | [jvm]<br>operator override fun [equals](../-rules/index.md#49267181%2FFunctions%2F-1216412040)(other: [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [get](../-rules/index.md#-353756012%2FFunctions%2F-1216412040) | [jvm]<br>operator fun [get](../-rules/index.md#-353756012%2FFunctions%2F-1216412040)(name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)): Column&lt;*&gt; |
| [hashCode](../-rules/index.md#-331409319%2FFunctions%2F-1216412040) | [jvm]<br>override fun [hashCode](../-rules/index.md#-331409319%2FFunctions%2F-1216412040)(): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [primaryKey](../-rules/index.md#525735072%2FFunctions%2F-1216412040) | [jvm]<br>fun &lt;[C](../-rules/index.md#525735072%2FFunctions%2F-1216412040) : [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)&gt; Column&lt;[C](../-rules/index.md#525735072%2FFunctions%2F-1216412040)&gt;.[primaryKey](../-rules/index.md#525735072%2FFunctions%2F-1216412040)(): Column&lt;[C](../-rules/index.md#525735072%2FFunctions%2F-1216412040)&gt; |
| [references](index.md#856426598%2FFunctions%2F-1216412040) | [jvm]<br>inline fun &lt;[C](index.md#856426598%2FFunctions%2F-1216412040) : [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html), [R](index.md#856426598%2FFunctions%2F-1216412040) : Entity&lt;[R](index.md#856426598%2FFunctions%2F-1216412040)&gt;&gt; Column&lt;[C](index.md#856426598%2FFunctions%2F-1216412040)&gt;.[references](index.md#856426598%2FFunctions%2F-1216412040)(referenceTable: Table&lt;[R](index.md#856426598%2FFunctions%2F-1216412040)&gt;, selector: ([AmendmentDTO](../-amendment-d-t-o/index.md)) -&gt; [R](index.md#856426598%2FFunctions%2F-1216412040)?): Column&lt;[C](index.md#856426598%2FFunctions%2F-1216412040)&gt; |
| [registerColumn](../-rules/index.md#-1907218187%2FFunctions%2F-1216412040) | [jvm]<br>fun &lt;[C](../-rules/index.md#-1907218187%2FFunctions%2F-1216412040) : [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)&gt; [registerColumn](../-rules/index.md#-1907218187%2FFunctions%2F-1216412040)(name: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), sqlType: SqlType&lt;[C](../-rules/index.md#-1907218187%2FFunctions%2F-1216412040)&gt;): Column&lt;[C](../-rules/index.md#-1907218187%2FFunctions%2F-1216412040)&gt; |
| [toString](../-rules/index.md#-509575384%2FFunctions%2F-1216412040) | [jvm]<br>open override fun [toString](../-rules/index.md#-509575384%2FFunctions%2F-1216412040)(): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| [transform](../-rules/index.md#675323752%2FFunctions%2F-1216412040) | [jvm]<br>fun &lt;[C](../-rules/index.md#675323752%2FFunctions%2F-1216412040) : [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html), [R](../-rules/index.md#675323752%2FFunctions%2F-1216412040) : [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)&gt; Column&lt;[C](../-rules/index.md#675323752%2FFunctions%2F-1216412040)&gt;.[transform](../-rules/index.md#675323752%2FFunctions%2F-1216412040)(fromUnderlyingValue: ([C](../-rules/index.md#675323752%2FFunctions%2F-1216412040)) -&gt; [R](../-rules/index.md#675323752%2FFunctions%2F-1216412040), toUnderlyingValue: ([R](../-rules/index.md#675323752%2FFunctions%2F-1216412040)) -&gt; [C](../-rules/index.md#675323752%2FFunctions%2F-1216412040)): Column&lt;[R](../-rules/index.md#675323752%2FFunctions%2F-1216412040)&gt; |

## Properties

| Name | Summary |
|---|---|
| [active](active.md) | [jvm]<br>val [active](active.md): Column&lt;[Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)&gt; |
| [alias](../-rules/index.md#643768950%2FProperties%2F-1216412040) | [jvm]<br>val [alias](../-rules/index.md#643768950%2FProperties%2F-1216412040): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)? |
| [amendId](amend-id.md) | [jvm]<br>val [amendId](amend-id.md): Column&lt;[Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)&gt; |
| [catalog](../-rules/index.md#1462050445%2FProperties%2F-1216412040) | [jvm]<br>val [catalog](../-rules/index.md#1462050445%2FProperties%2F-1216412040): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)? |
| [columns](../-rules/index.md#2120772425%2FProperties%2F-1216412040) | [jvm]<br>val [columns](../-rules/index.md#2120772425%2FProperties%2F-1216412040): [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;Column&lt;*&gt;&gt; |
| [description](description.md) | [jvm]<br>val [description](description.md): Column&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)&gt; |
| [entityClass](../-rules/index.md#-154271151%2FProperties%2F-1216412040) | [jvm]<br>val [entityClass](../-rules/index.md#-154271151%2FProperties%2F-1216412040): [KClass](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.reflect/-k-class/index.html)&lt;[AmendmentDTO](../-amendment-d-t-o/index.md)&gt;? |
| [index](--index--.md) | [jvm]<br>val [index](--index--.md): Column&lt;[Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)&gt; |
| [primaryKeys](../-rules/index.md#641857968%2FProperties%2F-1216412040) | [jvm]<br>val [primaryKeys](../-rules/index.md#641857968%2FProperties%2F-1216412040): [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;Column&lt;*&gt;&gt; |
| [referencedKotlinType](../-rules/index.md#1580874516%2FProperties%2F-1216412040) | [jvm]<br>val [referencedKotlinType](../-rules/index.md#1580874516%2FProperties%2F-1216412040): [KType](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.reflect/-k-type/index.html) |
| [referencedType](../-rules/index.md#-1165976043%2FProperties%2F-1216412040) | [jvm]<br>val [referencedType](../-rules/index.md#-1165976043%2FProperties%2F-1216412040): [Type](https://docs.oracle.com/javase/8/docs/api/java/lang/reflect/Type.html) |
| [ruleId](rule-id.md) | [jvm]<br>val [ruleId](rule-id.md): Column&lt;[Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)&gt; |
| [schema](../-rules/index.md#-1779279021%2FProperties%2F-1216412040) | [jvm]<br>val [schema](../-rules/index.md#-1779279021%2FProperties%2F-1216412040): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)? |
| [tableName](../-rules/index.md#-1061132051%2FProperties%2F-1216412040) | [jvm]<br>val [tableName](../-rules/index.md#-1061132051%2FProperties%2F-1216412040): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| [title](title.md) | [jvm]<br>val [title](title.md): Column&lt;[String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)&gt; |
