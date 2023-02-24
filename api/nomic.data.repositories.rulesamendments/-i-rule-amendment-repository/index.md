//[api](../../../index.md)/[nomic.data.repositories.rulesamendments](../index.md)/[IRuleAmendmentRepository](index.md)

# IRuleAmendmentRepository

[jvm]\
interface [IRuleAmendmentRepository](index.md)

Interface returns the obtained query when prompting the DB for Rules and Amendments

#### See also

jvm

| |
|---|
| [RulesAmendmentsModel](../../nomic.domain.entities/-rules-amendments-model/index.md) |

## Functions

| Name | Summary |
|---|---|
| [getRulesAmendments](get-rules-amendments.md) | [jvm]<br>abstract fun [getRulesAmendments](get-rules-amendments.md)(gameId: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)): Query<br>Collects the raw rule and amendment information for a specific game |

## Inheritors

| Name |
|---|
| [RuleAmendmentRepository](../-rule-amendment-repository/index.md) |
