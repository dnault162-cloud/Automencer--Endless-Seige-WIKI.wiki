<img width="1200" height="400" alt="ChatGPT Image Aug 18, 2026, 09_34_26 AM" src="https://github.com/user-attachments/assets/21244738-982f-4e64-8118-0dae319da6a0" />

# Programing Research
Programming Research controls how frequently `combat()` runs, how many commands it can execute, and which programming features are available.

## Execution speed
| Level | Execution/sec | Time between cycles |
| :--: | :--: | :--: |
| 0 | 1.00 | 1.00 sec |
| 1 | 1.25 | 0.80 sec |
| 2 | 1.50 | 0.67 sec |
| 3 | 1.75 | 0.57 sec |
| 4 | 2.00 | 0.50 sec |
| 5 | 2.25 | 0.44 sec |
| 6 | 2.50 | 0.40 sec |
| 7 | 2.75 | 0.36 sec |
| 8 | 3.00 | 0.33 sec |
| 9 | 3.25 | 0.31 sec |
| 10 | 3.50 | 0.29 sec |

Gear and timed minigames bonuses can increase execution speed beyond level 10.

## Action Capacity
Controls how many successful combat commands may activate during one execution
| Level | Successful action per cycle |
| :--: | :--: |
| 0 | 1 |
| 1 | 2 |
| 2 | 3 |
| 3 | 4 |
| 4 | 5 |
| 5 | 6 |

Basic attacks and defender skills consume capacity when successful. Failed skill attempt do not consume capacity, although they can consume Decision Budge

System commands such as potion handling and `start_round()` do not consume combat Action Capacity

Gear can provide additional Action Capacity

## Conditional Logic
Unlocks conditions and increases the number of combat commands the program may evaluate per cycle.

| Level | Unlock | Decision checks |
| :--: | :--: | :--: |
| 0 | Conditions remain dormant | 2 |
| 1 | Unlocks `if` conditions | 3 |
| 2 | Unlocks `and` and `or` | 4 |
| 3 | Additional tactical check | 5 |
| 4 | Additional tactical check | 6 |
| 5 | Additional tactical check | 7 |

Example:
`if enemy_count() >= 3:
    archer_multishot(min_targets=3)`

Level 2 example:
`if boss_alive() and skill_ready("mage_meteor"):
    mage_meteor(min_targets=1, target="boss")`

A condition that evaluates as false does not consume a Decision Check. An eligible combat command consumes one check when attempted, even if it fails because of cooldown, range, or missing targets.

## Variable Memory
Each level activates one numeric variable, following the order of ots first assignment in the script.
| Level | Active variables |
| :--: | :--: |
| 0 | 0 |
| 1 | First variable |
| 2 | First `2` variables |
| 3 | First `3` variables |
| 4 | First `4` variables |
| 5 | First `5` variables |
| 6 | First `6` variables |
| 7 | First `7` variables |
| 8 | First `8` variables |
| 9 | First `9` variables |
| 10 | First `10` variables |

Variable support:
`pressure = enemy_count()
emergencies += 1
pressure -= 2
multiplier *= 3
stored_gold /= 2`

Variables can store:
* Numeric values
* Unlocked query results
* Values from other unlocked variable

Variables values survive normal saving and loading. They reset whenever Combat is redeployed or the player Prestiges. Locked variables remain dormat.

The engine supports a maximum of ten declared variables, with values clamped between `-999,999,999` and `999,999,999`

## Function Memory
Each level activates one custom helper function, following the order the function appears after `combat()`.

| Level | Active helper functions |
| :--: | :--: |
| 0 | 0 |
| 1 | First helper |
| 2 | First `2` helpers |
| 3 | First `3` helpers |
| 4 | First `4` helpers |
| 5 | First `5` helpers |

Example: 
`def combat():
    emergency_protocol()

def emergency_protocol():
    if enemies_near_wall() >= 3:
        mage_frost_nova(min_targets=3)`

Helper-function rules:
* Must be defined after `combat()`.
* Cannot accept arguments.
* Share Combat's Action Capacity and Decision Budget.
* May call other unlocked helpers.
* Recursive calls are blocked.
* Maximum helper-call depth is eight `8`.
* Maximum of five `5` helpers can be declared.

Prestige keeps saved scripts but reset function memory research, causing helpers to remain dormant until researched again.

## Wave Automation
Unlocks round information and automatic round starting.

| Level | Unlock |
| :--: | :--: |
| 0 | No round queries or scripted round starting |
| 1 | `round_active()` |
| 2 | `round_ready()` |
| 3 | `round_number()` |
| 4 | `start_round()` with a three`3`-second delay between rounds. |
| 5 | Removes the three`3`-second delay, allowing immediate continuous round chaining. |

Complete example:
`def combat():
    if round_ready():
        start_round()`

At Level 5, the next round begins on the next available program cycle after the previous round ends.