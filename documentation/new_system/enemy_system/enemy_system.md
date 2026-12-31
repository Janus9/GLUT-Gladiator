# Enemy System

The Enemy System owns enemy behavior and lifetime. An enemy can use several sprites and records their IDs. The Sprite System stores the sprites, and the Animation System tracks their playback. See the [shared class diagram](../new_system.md) and [agent reference](agent.md).

## API Reference

| Method | Inputs and result | Implementation outline |
| --- | --- | --- |
| `System()` | Creates the Enemy System. | Initialize enemy storage and make the Sprite System available to enemy lifecycle code. The UML leaves dependency wiring open. |
| `~System()` | Destroys the Enemy System. | Release enemy-owned state. Coordinate sprite and playback cleanup with the other systems. The exact cleanup owner is still open. |

The UML currently sketches the lifecycle but leaves spawn, update, removal, and persistence method signatures open.

## Enemy Lifecycle

| Operation | Intended behavior |
| --- | --- |
| Spawn | Create each renderable part through `sprite::System::createSprite()`, then retain its returned ID on the enemy. Bind or start the appropriate clip for that sprite. |
| Update | Decide movement, facing, attacks, and animation transitions from gameplay state. Issue playback commands when those decisions change. |
| Remove | Remove the enemy's sprites and their animation instances. Each sprite ID is enough to identify both records. |

## Orc Playback Example

Register `idle`, `walk`, and `attack` clips with suffixes `n`, `ne`, `e`, `se`, `s`, `sw`, `w`, and `nw`. An orc moving northeast starts `orc.walk_ne` as a loop. When it chooses to attack, it can start the attack immediately or record the walk's `cyclesCompleted` value and wait for it to change while the same playback stays bound. Once the attack reaches `IDLE`, choose the next walk or idle clip from current movement and facing.

The enemy owns that pending decision. The [Animation System API](../animation_system/animation_system.md#api-reference) supplies the playback commands and status query.
