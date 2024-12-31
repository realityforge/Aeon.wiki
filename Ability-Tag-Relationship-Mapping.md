Abilities within GAS have properties `AbilityTagsToBlock`, `AbilityTagsToCancel`, `ActivationRequiredTags`, `ActivationBlockedTags` that allow the game developer to control how abilities interact with other abilities.

However, the implementation requires that each of these properties are exact matches. So if we have a system that contains the abilities:

* `Player.Ability.Attack`
* `Player.Ability.HitReact`
* `Player.Ability.EquipWeapon`
* `Player.Ability.UnequipWeapon`
* `Player.Ability.HeavyAttack`
* ...

And we want the `Player.Ability.HitReact` ability to block and cancel all abilities under the `Player.Ability` parent tag, then we would need to explicitly list every ability in the `AbilityTagsToBlock` and `AbilityTagsToCancel` properties of the `Player.Ability.HitReact` ability. Then we add a new ability `Player.Ability.CastSpell` we would need to come back and alter the `Player.Ability.HitReact` ability again. The complexity of managing these inter-ability relationships gets complex, particularly when multiple developers are simultaneously creating and modifying abilities.

An alternative solution is to extract the relationships between abilities into an external asset and manage the relationship using rule-like structures. This means you can create a rule such that ...


# References

* [Gameplay Ability System Course - Post 7](https://forums.unrealengine.com/t/gameplay-ability-system-course-project-development-blog/1419542/#post_7) - A course by [@DevinSherry](https://dev.epicgames.com/community/api/user_profiles/tab-redirect/about?discourse_username=DevinSherry) that explains both the code required and motivations for the code.
