//[api](../../../index.md)/[nomic.domain.rulesamendments](../index.md)/[RuleAmendmentDomain](index.md)

# RuleAmendmentDomain

[jvm]\
@Service

class [RuleAmendmentDomain](index.md)(ruleAmendmentRepository: [RuleAmendmentRepository](../../nomic.data.repositories.rulesamendments/-rule-amendment-repository/index.md)) : [IRuleAmendmentDomain](../-i-rule-amendment-domain/index.md)

Implementation of the [IRuleAmendmentDomain](../-i-rule-amendment-domain/index.md) uses [RuleAmendmentRepository](../../nomic.data.repositories.rulesamendments/-rule-amendment-repository/index.md) as a data layer

#### See also

jvm

| |
|---|
| [IRuleAmendmentDomain](../-i-rule-amendment-domain/index.md) |
| [RuleAmendmentRepository](../../nomic.data.repositories.rulesamendments/-rule-amendment-repository/index.md) |

#### Parameters

jvm

| | |
|---|---|
| ruleAmendmentRepository | the instance of [RuleAmendmentRepository](../../nomic.data.repositories.rulesamendments/-rule-amendment-repository/index.md) to use as a data collector |

## Constructors

| | |
|---|---|
| [RuleAmendmentDomain](-rule-amendment-domain.md) | [jvm]<br>fun [RuleAmendmentDomain](-rule-amendment-domain.md)(ruleAmendmentRepository: [RuleAmendmentRepository](../../nomic.data.repositories.rulesamendments/-rule-amendment-repository/index.md)) |

## Functions

| Name | Summary |
|---|---|
| [getRulesAmendments](get-rules-amendments.md) | [jvm]<br>open override fun [getRulesAmendments](get-rules-amendments.md)(gameId: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)): [MutableList](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-mutable-list/index.html)&lt;[RulesAmendmentsModel](../../nomic.domain.entities/-rules-amendments-model/index.md)&gt;<br>Collects and formats the rules and amendments data |
