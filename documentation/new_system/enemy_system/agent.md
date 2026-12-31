# Enemy System Agent Reference

Use the [Enemy System API and lifecycle](enemy_system.md) and [shared UML](../new_system.md) together.

- Enemies own gameplay state, facing, and the IDs of their visual parts. Sprite storage belongs to the Sprite System. Clip registration and playback belong to the Animation System.
- An enemy chooses when to interrupt a loop, wait for a loop cycle, or start another clip. Only issue a play call when a restart is intended.
- To finish a walk cycle before attacking, the enemy tracks a pending attack and a `cyclesCompleted` baseline for the current playback. Refresh the baseline if another play call replaces that playback.
- After a one-shot reaches `IDLE`, choose the next clip based on the enemy's current movement and facing. Combat timing is gameplay state.
- Enemy removal requires sprite and animation cleanup for its stored IDs. Lifecycle signatures and the exact cleanup owner are open.
