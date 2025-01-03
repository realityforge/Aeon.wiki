Abilities within GAS have properties `AbilityTagsToBlock`, `AbilityTagsToCancel`, `ActivationRequiredTags`, `ActivationBlockedTags` that allow the game developer to control how abilities interact with other abilities.

However, the implementation requires that each of these properties are exact matches. So if we have a system that contains the abilities:

* `Player.Ability.Reaction.HitReact`
* `Player.Ability.Type.Attack`
* `Player.Ability.Type.EquipWeapon`
* `Player.Ability.Type.UnequipWeapon`
* `Player.Ability.Type.HeavyAttack`
* ...

And we want the `Player.Ability.Reaction.HitReact` ability to block and cancel all abilities under the `Player.Ability.Type` parent tag, then we would need to explicitly list every ability in the `AbilityTagsToBlock` and `AbilityTagsToCancel` properties of the `Player.Ability.Reaction.HitReact` ability. Then we add a new ability `Player.Ability.CastSpell` we would need to come back and alter the `Player.Ability.HitReact` ability again to add it to the `AbilityTagsToBlock` and `AbilityTagsToCancel` properties. The complexity of managing these inter-ability relationships gets complex, particularly when multiple developers are simultaneously creating and modifying abilities.

An alternative solution is to extract the relationships between abilities into an external asset and manage the relationship using rule-like structures. This means you can create a rule for `Player.Ability.Type` ability that specifies an `ActivationBlockedTags` containing `Player.Ability.Reaction.HitReact` which would mean that the hit reaaction ability would effectively block any ability with a tag under  the `Player.Ability.Type` parent tag. This is much easier to maintain and dos not require constant updating as new abilities are added. This is the solution that was presented in Lyra by Epic Games although the concept has been evolved in several other examples and tutorials. 

The Lyra design has been adopted within Aeon. To implement this we needed to use a custom `AbilitySystemComponent` and override the `ApplyAbilityBlockAndCancelTags(...)` method and use a custom `GameplayAbility` parent class that overrides the `DoesAbilitySatisfyTagRequirements(...)` method. Then we need to ensure that when the custom `AbilitySystemComponent` is assigned to an actor, it is configured with a reference to the `TagRelationshipMapping` instance.

It should be noted that in Lyra and the other customized GAS platforms, the `TagRelationshipMapping` does not provide a mechanism for adding to the `SourceBlockedTags`, the `SourceRequiredTags`, the `TargetBlockedTags` and the `TargetRequiredTags` for an ability. It is unclear why this is but Aeon has followed these conventions but may add them in the future if required.


# References

* [Gameplay Ability System Course - Post 7](https://forums.unrealengine.com/t/gameplay-ability-system-course-project-development-blog/1419542/#post_7) - A course by [@DevinSherry](https://dev.epicgames.com/community/api/user_profiles/tab-redirect/about?discourse_username=DevinSherry) that explains both the code required and motivations for the code.
* [Gameplay Tag Relationships](https://www.thegames.dev/?p=96) by [Kaos Spectrum](https://www.thegames.dev/?author=2)