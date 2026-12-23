# Our names

The port uses this disassembly's names. What it has beside them:

| address | this disassembly | ours | what it is |
|---|---|---|---|
| `01:5EDD` | was `data_01_5edd` | `fireHomingPatternPointers` (now the label) | 16 pointers to the step patterns the homing Fire spell follows |
| `03:7B96` | `data_03_7b96` | `Npc.METASPRITE_CPU_ADDRESS` | the metasprite table of ordinary enemies: 12 entries of 3 bytes, named in their `NPC_DATA`. Not renamed: other NPCs have tables of their own beside it |
| `03:4E15` to `03:4E54` | `call_03_4e15` | `NpcAction.UNDEFINED_TABLE_FIRST`, `_LAST` | action numbers whose dispatch lands outside the handlers |

## Names of ours in older notes

Upstream renamed these after our notes were written: `call_00_1815` is `prepareTileScriptOrSpikeDamage`, `call_00_2f03` is
`createSpecialEffect_trampoline`, `call_01_5b46` is `advanceAttackFrameAndCallFunctionNormal`, `call_01_5c9f` is
`advanceAttackFrameAndCallFunction07`, `call_01_5db6` is `createSpecialEffect`.
