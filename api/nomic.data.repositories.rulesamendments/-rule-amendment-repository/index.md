//[api](../../../index.md)/[nomic.data.repositories.rulesamendments](../index.md)/[RuleAmendmentRepository](index.md)

# RuleAmendmentRepository

[jvm]\
@Repository

class [RuleAmendmentRepository](index.md)(db: Database) : [IRuleAmendmentRepository](../-i-rule-amendment-repository/index.md)

Implementation of the [IRuleAmendmentRepository](../-i-rule-amendment-repository/index.md) uses Ktorm Database as the data access layer

#### See also

jvm

| |
|---|
| [IRuleAmendmentRepository](../-i-rule-amendment-repository/index.md) |
| Database |

#### Parameters

jvm

| | |
|---|---|
| db | the connected instance of org.ktorm.database.Database to use as the database |

## Constructors

| | |
|---|---|
| [RuleAmendmentRepository](-rule-amendment-repository.md) | [jvm]<br>fun [RuleAmendmentRepository](-rule-amendment-repository.md)(db: Database) |

## Functions

| Name | Summary |
|---|---|
| [getRulesAmendments](get-rules-amendments.md) | [jvm]<br>open override fun [getRulesAmendments](get-rules-amendments.md)(gameId: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)): Query<br>Collects the raw rule and amendment information for a specific game |
