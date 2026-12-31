# Sprite System

The Sprite System stores and draws renderable objects. A `Config` supplies the initial visual fields. The stored `Instance` also holds the ID assigned by the system. See the [shared class diagram](../new_system.md) and [agent reference](agent.md).

## API Reference

| Method | Inputs and result | Implementation outline |
| --- | --- | --- |
| `System(animation::System&)` | Creates a Sprite System using an existing Animation System. | Keep a non-owning reference or pointer for frame queries. Initialize sprite storage and the ID generator. |
| `~System()` | Destroys the Sprite System. | Release sprite storage and any rendering resources it owns. Coordinate shutdown with any outstanding disk work once the async contract is defined. |
| `uint64_t createSprite(Config config)` | Stores a sprite and returns its assigned ID. There is no invalid-config failure result. | Copy position, size, and layer. Clamp opacity to `[0, 1]` and use zero for NaN. Keep rotations in `[0°, 360°)` and use zero for NaN or any angle outside that interval. Generate a random 64-bit ID and retry until insertion into the reservation set succeeds, then append the instance. |
| `bool removeSprite(uint64_t id)` | The intended result is `true` when a sprite is removed and `false` when the ID is missing. | Locate the live sprite and remove it. The current reservation set stores IDs only, so it cannot locate a vector slot. An ID-to-index lookup would support swap-and-pop if draw order within a layer permits reordering. The owner of animation cleanup and the reservation behavior for unloading versus permanent removal still need to be specified. |
| `void update(double dt)` | Accepts elapsed time for a sprite-system update and returns nothing. | The UML reserves this entry point. Per-tick sprite work and update order are still open. Playback advancement belongs to the Animation System. |
| `void draw(Vec2f cameraPos)` | Draws visible sprites relative to the camera and returns nothing. | Skip zero-opacity sprites, resolve frame data, build vertex data, and submit texture batches within the layer order. The batch layout and texture handle lookup still need to be finalized. |
| `bool saveToDiskAsync()` | Requests an asynchronous save of sprite records. | Capture consistent sprite data, including existing IDs, for background serialization. The meaning of the returned `bool`, completion reporting, and the disk layout still need to be specified. |
| `bool loadFromDiskAsync()` | Requests asynchronous loading of sprite records. | Read and validate records off the update path, then publish them into sprite storage and restore their original IDs in the reservation set. The meaning of the returned `bool`, completion reporting, and conflicts with existing IDs still need to be specified. |

## Flowcharts

## CreateSprite Method Flowchart

``` mermaid
flowchart TD
    Create["createSprite(config)"]
    Init["Create a sprite instance<br/>Copy position, size, and layer from config"]
    SpriteMap@{ shape: das, label: "spriteMap (reserved sprite IDs)" }
    SpriteList@{ shape: bow-rect, label: "spriteList" }

    Create --> Init --> OpacityNaN{"Is config.opacity NaN?"}
    OpacityNaN -->|Yes| ZeroOpacity["Set instance.opacity to 0"] --> RotationCheck
    OpacityNaN -->|No| ClampOpacity["Clamp config.opacity to [0, 1] and store it"] --> RotationCheck

    RotationCheck{"Is config.rotation NaN, below 0°, or at least 360°?"}
    RotationCheck -->|Yes| ZeroRotation["Set instance.rotation to 0°"] --> GenerateID
    RotationCheck -->|No| CopyRotation["Copy config.rotation"] --> GenerateID

    GenerateID["Generate a random uint64_t candidate ID"] --> SpriteMap
    SpriteMap --> Reserved{"Did inserting the candidate ID succeed?"}
    Reserved -->|No, ID already reserved| GenerateID
    Reserved -->|Yes| AssignID["Assign the reserved ID to the instance"]
    AssignID --> Store["Append the instance"] --> SpriteList --> ReturnID["Return the sprite ID"]
```

The ID set covers sprites that still exist in the world, including unloaded sprites in the save. Loading restores their existing IDs. `createSprite()` returns the new ID after storing the instance.

## Sprite System Flow Chart
``` mermaid
flowchart LR
    Start(("Program Start"))

    subgraph sprite
        draw(["`draw`"])
        buildVBO["`buildVBO`"]
    end

    subgraph animation
        getTextureData["`getTextureData`"]
    end

    draw --> buildVBO
    buildVBO --> draw_cond{"`for each **sprite** in **spritelist**`"}
    draw_cond --> |do| draw_cond2{"`is opacity > 0?`"}
    draw_cond2 --> |"yes"| getTextureData
    draw_cond2 --> |"no"| draw_cond
    draw_cond --> |end| draw_cond3{"`for each **texture** in TODO`"}
    draw_cond3 --> |do| glDrawElements["call glDrawElements to draw all sprite instances using the texture"]
```

## Draft Sprite Disk Layout

The offsets and total below are placeholders from the original design. The binary layout still needs to be specified.

**Sprite Disk Storage**
| Offset | Field       | Data Type  | Size | Description          |
|--------|-------------|------------|------|----------------------|
| 0x00   | Id          | uint64_t   | 8    | Unique Id            |
| 0x00   | Pos X       | float      | 4    | Position X           |
| 0x00   | Pos Y       | float      | 4    | Position Y           |
| 0x00   | Size X      | float      | 4    | Texture Width        |
| 0x00   | Size Y      | float      | 4    | Texture Height       |
| 0x00   | Ocapacity   | float      | 4    | [0.0 - 1.0]          |
|        | **Total**   |            | 9999 |                      |
