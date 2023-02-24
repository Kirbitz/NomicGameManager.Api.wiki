//[api](../../../index.md)/[nomic.api](../index.md)/[RulesAmendments](index.md)

# RulesAmendments

[jvm]\
@RestController

@RequestMapping(value = [&quot;api&quot;])

class [RulesAmendments](index.md)(val ruleAmendmentDomain: [RuleAmendmentDomain](../../nomic.domain.rulesamendments/-rule-amendment-domain/index.md))

## Constructors

| | |
|---|---|
| [RulesAmendments](-rules-amendments.md) | [jvm]<br>fun [RulesAmendments](-rules-amendments.md)(ruleAmendmentDomain: [RuleAmendmentDomain](../../nomic.domain.rulesamendments/-rule-amendment-domain/index.md)) |

## Functions

| Name | Summary |
|---|---|
| [getRulesAmendments](get-rules-amendments.md) | [jvm]<br>@GetMapping(value = [&quot;rules_amendments/{gameid}&quot;])<br>fun [getRulesAmendments](get-rules-amendments.md)(@PathVariable(value = &quot;gameid&quot;)gameId: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)): ResponseEntity&lt;[Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)&gt; |

## Properties

| Name | Summary |
|---|---|
| [ruleAmendmentDomain](rule-amendment-domain.md) | [jvm]<br>val [ruleAmendmentDomain](rule-amendment-domain.md): [RuleAmendmentDomain](../../nomic.domain.rulesamendments/-rule-amendment-domain/index.md) |
