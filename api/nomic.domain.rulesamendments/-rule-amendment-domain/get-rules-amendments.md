//[api](../../../index.md)/[nomic.domain.rulesamendments](../index.md)/[RuleAmendmentDomain](index.md)/[getRulesAmendments](get-rules-amendments.md)

# getRulesAmendments

[jvm]\
open override fun [getRulesAmendments](get-rules-amendments.md)(gameId: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)): [MutableList](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-mutable-list/index.html)&lt;[RulesAmendmentsModel](../../nomic.domain.entities/-rules-amendments-model/index.md)&gt;

Collects and formats the rules and amendments data

#### Return

The list of [RulesAmendmentsModel](../../nomic.domain.entities/-rules-amendments-model/index.md) objects to pass back to the API layer

#### Parameters

jvm

| | |
|---|---|
| gameId | The id of the game to collect rule and amendment data on |
