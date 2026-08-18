# Programming Research

## Execution Speed
| Level | Executions/sec | Time between cycles |
| :--:  |  :--: |    :--:  |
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

## Action Logic
| level | Effect |
| :--: | :--: |
| 0 | No `if` conditions. Two tactical decisions per Cycle. |
| 1 | Unlock basic `if` conditions. Three decisions per cycle. |
| 2 | Unlocks `and` and `or`. Four decissions per cycle. |
| 3 | Five decisions per cycle. |
| 4 | Six decisions per cycle. |
| 5 | seven decisions per cycle. |

## Variable Memory
Allows <1> variable per level, Max level 10.

## Function Memory
Allows <1> helper function per level, Max level 5.

## Wave Automation
| level | Unlock |
| :--: | :--: |
| 0 | Rounds must be started manually. |
| 1 | Unlocks <round_active()>. |
| 2 | Unlocks <round_ready()>. |
| 3 | Unlocks <round_number()>. |
| 4 | Unlocks <start_round()>, with a forced three-second break after each round. |
| 5 | Removes the force break, allowing the next round to start immediately. |



