# General
<details>
<summary><strong> What is Automancer:Endless Siege?</strong></summary>
Automancer is and endless tower-defence game where you program an Archer, Mage, and Swordsman to defend a wall. Research unlocks more commands, information, skills, and automation options. [Core Gameplay Loop](url)
</details>
<details>
<summary><strong>Is the game truly endless?</strong></summary>
Yes. There is no final round. Enemies continue scaling while players improve through research, equipment, minigames, specializations, and repeated Prestiges. Some research branches have maximum levels, while core damage and defensive upgrades can continue indefinitely. [Prestige](url)
</details>
<details>
<summary><strong>Is this real Python?</strong></summary>
No. Automancer uses a safe, restricted language inspired by Python. It supports documented functions, conditions, variables, and helper functions but does **NOT** support arbitrary Python libraries, imports, files, networking, or unrestricted code. [Language Rules](url)
</details>
<details>
<summary><strong>Do i need programming experience?</strong></summary>
No. The starter templates can operate the defenders immediately. Players can gradually learn conditions, targeting, and helper functions as they purchase Programming Research. [First Combat Program](url)
</details>
<details>
<summary><strong>What platforms will the game support?</strong></summary>
The current development build is tested through Godot on desktop. Android is the primary planned mobile platform, with installation details coming once a downloadable build is available. [Installation](url)
</details>
<details>
<summary><strong>Does the game continue  while the editor is open?</strong></summary>
Yes. Combat continues while the Automation Studio is open. Desktop uses separate editor windows, while mobile displays a full-screen editor with the battle continuing unseen behind it. Only pressing **Deploy** changes the active program [Editing During Combat](url)
</details>

# Scripting

<details>
<summary><strong>Why did my script compile but a command does nothing?</strong></summary>
Known commands may compile while remaining dormant because their research is locked. Commands can also fail because of cooldowns, resources, missing defenders, range, targeting, action capacity, or decision budget. [Command Requirements](url)
</details>
<details>
<summary><strong>Why are only one or two commands firing?</strong></summary>
The program may evaluate many commands, but Action Capacity limits how many successful combat actions can activate during each cycle. Decision Budget also limits how many eligible commands may be attempted.[Action Capacity](url)
</details>
<details>
<summary><strong>What is the difference between Execution speed, Action Capacity, and Decision Budget?</strong></summary>
Execution Speed controls how frequently `combat()` runs, Action capacity controls how many combat action can succeed during each run. Decision Budget controls how many eligible combat commands may be attempted, including attempts that fail. [Programming Research](url)
</details>
<details>
<summary><strong>Does editing automatically change the Active Program?</strong></summary>
No. Changes remain drafts until **Deploy** is pressed for that specific program. Deploying Combat does not replace Formation or any minigame program [Deploying Programs](url)
</details>
<details>
<summary><strong>What happens when deployment produces an error?</strong></summary>
The editor displays the affected line and error. The newly edited program is rejected, and the last successfully compiled version continues operating. [Compilation Errors](url)
</details>
<details>
<summary><strong>Can locked commands remain inside my script?</strong></summary>
Yes. Recognized commands can remain in the program before their research is unlocked. They stay dormant until their requirements are met. Completely unknown or incorrectly written commands will still produce a compilation error [Dormant Commands](url)
</details>
<details>
<summary><strong>Are varaibles saved?</strong></summary>
Yes. Active variables values survive ordinary saving and loading. They reset when combat is redeployed or when the player  Prestiges. [Variable Memory](url)
</details>
<details>
<summary><strong>Why is my helper function dormant?</strong></summary>
Function Memory activates helpers according to their source order. Function Memory level 1 activates the first helper, level 2 activates the first two, and so forth. [Function Memory](url)
</details>
<details>
<summary><strong>Can helper function call each other?</strong></summary>
Yes, provided both helpers are unlocked. They cannot accept arguements, recursion is blocked, and all helper actions share the main program's Action Capacity and Decision Budget. [Function Memory](url)
</details>
<details>
<summary><strong>Why isn't start_round() working?</strong></summary>
`start_round()` requires Wave Automation level 4. It also fails during an active round, game over, or minigame. Level 4 enforces a three-second delay between rounds; Level 5 removes that delay. [Wave Automation](url)
</details>

# Defenders and Formation
<details>
<summary><strong>Why isn't my defender attacking?</strong></summary>
The defender may be out of range, recharging, missing from the Formation, or unable to target that enemy. Once Combat contains a defender attack commands, automatic attacks are disabled and the script becomes responsible for ordering attacks. [Defender Commands](url)
</details>
<details>
<summary><strong>What range does each defender have?</strong></summary>
Swordsman has a base range of one tile. Archer and mage have a base range of two tiles. Certain specialization and gear bonuses can extend those ranges. [Range](url)
</details>
<details>
<summary><strong>Why can't the Swordsman attack Flying enemies?</strong></summary>
Flying enemies cannot be targeted by the Swordsman. Use the Archer or Mage to handle them and detect them through Trait Scanner research [Flying](url)
</details>
<details>
<summary><strong>When do formation changes take effect?</strong></summary>
Deploying formation saves the new instructions, but existing defenders do not immediately move. The new Formation is executed when the battlefield rotates. [Deployment](url)
</details>
<details>
<summary><strong>Why did my defenders move?</strong></summary>
The battlefield and its valid placement positions regenerate every ten rounds. When the new map appears, the deployed Formation Program repositions the defenders using the new numbered slots. [Map Rotation](url)
</details>
<details>
<summary><strong>How frequently does the battlefield change?</strong></summary>
One battlefield is used for round 1-10, another for rounds 11-20, and so forth. A new path and placement layout are generated at the beginning of every ten-round group. [Map Rotation](url)
</details>
<details>
<summary><strong>What do the numbered placement position mean?</strong></summary>
Each battlefield generates twelve valid positions near diffrent portions of the enemy path. Formation commands use these numbers to determine where each defender should be deployed. [Placement Slots](url)
</details>
<details>
<summary><strong>Can multiple defenders use skills during the same execution?</strong></summary>
Yes. Multiple defenders may attack or use skills during one cycle if enought Action Capacity and Decision Budget are available. Every command must still satisfy its own cooldown, range, target, and research requirements. [Action Capacity](url)
</details>

# Skills and Sensors
<details>
<summary><strong>Why isn't researched skill firing?</strong></summary>
The defender may be missing, the skill may be cooling down, or there may not be enough valid enemies within that defender's range. Target, Lane, Specialization, Action Capacity, and Decision Budget can also prevent activation. [Skills Not Firing](url)
</details>
<details>
<summary><strong>What does `min_targets=` mean?</strong></summary>

</details>

<details>
<summary><strong>what does `reserve=` mean?</strong></summary>

</details>

<details>
<summary><strong>why is `lane=` being ignored?</strong></summary>

</details>

<details>
<summary><strong>How do targeting priorities work?</strong></summary>

</details>

<details>
<summary><strong>Why can't i use `target="fastest"`?</strong></summary>

</details>

<details>
<summary><strong>How can i determine exactly why a skill failed?</strong></summary>

</details>

<details>
<summary><strong>What does each `skill_status()` code mean?</strong></summary>

</details>

# Rounds and Enemies

<details>
<summary><strong>When does the map rotate?</strong></summary>

</details>

<details>
<summary><strong>When do Mini Bosses appear?</strong></summary>

</details>

<details>
<summary><strong>When do Big Bosses appear?/strong></summary>

</details>

<details>
<summary><strong>Why do some enemies attack from range?</strong></summary>

</details>

<details>
<summary><strong>What are enemy traits?</strong></summary>

</details>

<details>
<summary><strong>Why can't i see or target a stealth enemy?</strong></summary>

</details>

<details>
<summary><strong>Why did the wall take damage even though enemies had not reached it?</strong></summary>

</details>

# Gear and Loot

<details>
<summary><strong>How do i obtain equipment?</strong></summary>

</details>

<details>
<summary><strong>Why didn't i receive gear from a normal enemy?</strong></summary>

</details>

<details>
<summary><strong>What do items rarities mean?</strong></summary>

</details>

<details>
<summary><strong>Why can't two items with the same base name have diffrent stats?</strong></summary>

</details>

<details>
<summary><strong>What are prefixes and affixes?</strong></summary>

</details>

<details>
<summary><strong>Are some items defender-specific?</strong></summary>

</details>

<details>
<summary><strong>How do i equip two rings?</strong></summary>

</details>

<details>
<summary><strong>What does salvaging provide?</strong></summary>

</details>

<details>
<summary><strong>Does Loot Analysis affect chests?</strong></summary>

</details>

<details>
<summary><strong>Can Golden Chest produce Legendary Items?</strong></summary>

</details>

<details>
<summary><strong>What does Void Chest Garantee?</strong></summary>

</details>

# Minigames

<details>
<summary><strong>How are minigames unlocked?</strong></summary>

</details>

<details>
<summary><strong>Does combat continue during a minigame?</strong></summary>

</details>

<details>
<summary><strong>Does each minigame use a separate script?</strong></summary>

</details>

<details>
<summary><strong>What rewards can each minigame provide?</strong></summary>

</details>

<details>
<summary><strong>How do i timed bonuses stack?</strong></summary>

</details>

<details>
<summary><strong>What are Golden Keys and Void Keys used for?</strong></summary>

</details>

# Death, Saving, and Prestige

<details>
<summary><strong>What happens when Wall Health reaches zero?</strong></summary>

</details>

<details>
<summary><strong>Is my current round saved?</strong></summary>

</details>

<details>
<summary><strong>What progress survives death?</strong></summary>

</details>

<details>
<summary><strong>What does Prestige reset?</strong></summary>

</details>

<details>
<summary><strong>What survives prestige?</strong></summary>

</details>

<details>
<summary><strong>When can i first prestige?</strong></summary>

</details>

<details>
<summary><strong>How is the Prestige bonus calculated?</strong></summary>

</details>

<details>
<summary><strong>Does Prestiging later provide a larger bonus?</strong></summary>

</details>

<details>
<summary><strong>Are my programs deleted during a prestige?</strong></summary>

</details>

# Technical Problems

<details>
<summary><strong>My program deployed but nothing is happening.</strong></summary>

</details>

<details>
<summary><strong>My skills stopped firing after changing the script.</strong></summary>

</details>

<details>
<summary><strong>My save loaded at the wrong round.</strong></summary>

</details>

<details>
<summary><strong>The editor opened over the game.</strong></summary>

</details>

<details>
<summary><strong>A button is covering another button.</strong></summary>

</details>

<details>
<summary><strong>Enemies or attacks are invisible</strong></summary>

</details>

<details>
<summary><strong>Where should i report a bug?</strong></summary>

</details>

<details>
<summary><strong>What information should i include in a bug report?</strong></summary>

</details>