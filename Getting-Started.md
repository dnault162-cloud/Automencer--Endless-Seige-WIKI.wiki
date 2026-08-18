# What is Automancer?
Briefly explain:
* Endless tower-defence game controlled through scripting.
* Players program Archer, Mage, and Swordsman defenders.
* The ojbective is to protect the wall for as many round as possible.
* Research gradually unlocks more programming commands and automation.

# The Core Gameplay Loop
1. Configure defender placement
2. Write or modify the combat program.
3. Deploy the programs.
4. Start the round.
5. Earn gold and enemy materials.
6. Purchase research.
7. Collect, equip, or salvage gear.
8. Survive increasingly difficult rounds.
9. Prestige and beging again with permanent power.

# Your First Formation

* Opening the Formation editor.
* Placing the Archer, Mage, and Swordsman positions.
* Placement numbers represent valid battlefield position.
* Swordsman has one-tile range.
* Archer and mage have two-tile range.
* Formation changes apply when the map rotation occurs.
* Maps rotate every ten rounds

# Your First Combat Program
* `combat()` is evaluated repeatedly.
* Opening the editor does **NOT** pause combat.
* Editing does **NOT** affect the active program until **Deploy** is pressed.
* Commands execute from top to bottom.
* Basic attacks should be placed before complicated skills when starting out.
* Locked commands compile but remain dormat until their require research is purchased.

# Starting and Surviving the First Round
* Enemies follow the generated path toward the wall.
* Melee enemies must reach the wall.
* Ranged enemies stop earlier and attack from range.
* Defender attacks only work when enemies are within their range.
* The run ends when the Wall Health reaches zero `0`.
* Rewards and progress are saved between sessions.

# Recommended Early Research
* [Execution Speed](https://github.com/dnault162-cloud/Automencer--Endless-Seige-WIKI/wiki/Programming#execution-speed)
* [Action Capacity](https://github.com/dnault162-cloud/Automencer--Endless-Seige-WIKI/wiki/Programming#action-capacity)
* [Conditional Logic](https://github.com/dnault162-cloud/Automencer--Endless-Seige-WIKI/wiki/Programming#conditional-logic)
* [Enemy Scanner](url)
* [Defender Damage](url)
* Then begin purchasing class-specific skills and cooldown upgrades.

# Important Early Milestone
* **Every 10 rounds:** new battlefield and Mini Boss
* **Every 25 rounds:** Big boss.
* **Bosses:** Primary source of randomized equipment.
* **Round 25:** First prestige opportunity.
* Later progression introduces new enemy families, materials, traits, minigames, keys, chests, and stronger gear.

# Gear and Inventory
* Bosses can drop randomized equipment.
* Items roll diffrent prefixes, affixes, stats, and rarity.
* Some equiment is defender-specific.
* Unwanted equipment can be salvage.
* Gear may improve damage, cooldown, wall strength, Action Capacity, or Execution Speed.