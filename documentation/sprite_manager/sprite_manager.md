# Sprite Manager System Diagram

## Summary

**Engine Manager System Design**
A system comprises of a "Manager" and an "Engine" class. The Manager is in charge of memory, and holds methods for adding, removing, or modifiying memory. 
The Manager is also responsible clearing memory. The Engine is in charge of computations, drawing and/or update loops, as well as async calls and thread handling. This means the engine is also responsible for performing file read/writes,
and coordinating with the manager for memory flows.  

An example/

The Sprite Engine is in charge of drawing the sprites the manager holds in memory every draw loop, as well as performing checks for each sprite. 
Because of this, managers and engines always hold a reference to one another controlled by the "System". 

**Animation System**
 - Manager
    - Stores registered animations
    - Stores active animations tied to a spriteID.
 - Engine
    - No drawing. Animations are drawn by the sprite engine.
    - Performs animation looping and data mutation.

**Sprite System**
 - SaveToDiskAsync():
    - Saves all sprites in memory to disk
    - Does not remove them from memory
 - SaveToDiskAsync(vector<uint64_t> ids):
    - Saves all sprites of matching ids in memory to disk  
    - Does not remove them from memory
 - UnloadAsync()
    - Unloads all sprites in memory (clears the buffer)
    - Does not save them first!
 - UnloadAsync(vector<uint64_t> ids)
    - Unloads all sprites of matching ids in memory (clears them from the buffer)
    - Does note save them first!
 - LoadFromDiskAsync(vector<uint64_t> ids)
    - Loads all sprites of matching ids from disk into memory 
    - They are added so existing memory is maintained
 - GetAsyncStatus() : AsyncState
 
 - What happens if we do multiple calls too close???
    - ex/ 
        spriteEngine.SaveToDiskAsync({100, 101});
        spriteEngine.SaveToDiskAsync({200, 201});

        What happens? 
        I want it to be queued up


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

## Class Diagram

``` mermaid
    classDiagram

        namespace texture {
            class TextureEntry {
                <<struct>>
                id : GLuint
                width : int
                height : int
            }

            class TextureManager {
                <<class>>
                +reload : bool
                +getTextureEntry : TextureEntry
                -textureMap : unorderedMap[string, TextureEntry]
            }
        }

        namespace enemy {
            
            class EnemySystem["System"] {
                <<class>>
            }

            class EnemyEngine["Engine"] {
                <class>
                +update() void
            }

            class EnemyManager["Manager"] {
                <<class>>
            }
        }

        namespace sprite {
            class SpriteInstance["Instance"] {
                <<struct>>
                id : uint64
                hasCollision : bool 
                opacity : float
                pos : Vec2f
                size : Vec2f
                collisionSize : Vec2f
            }

            class SpriteSystem["System"] {
                <<class>>
                System()
                ~System()

                +createSprite() uint64
                +removeSprite(uint64 Instance) bool
               
                +update(double dt) void
                +draw(Vec2f cameraPos) void

                +saveToDiskAsync() bool

                -spriteMap : unordered_set[int]
                -spriteList : vector[uint64]
            }
        }

        namespace common {
            class CommonUVMap["UVMap"] {
                <<struct>>
                u0 : float
                u1 : float
                v0 : float
                v1 : float
            }
        }

        namespace animation {

            class Direction {
                <<enum class>>
                NONE
                NORTH
                NORTH_EAST
                EAST
                SOUTH_EAST
                SOUTH
                SOUTH_WEST
                WEST
                NORTH_WEST
            }

            class AnimationData["Data"] {
                <<struct>>
                config : Config
                textureEntry : TextureEntry
                frameData : vector[UVMap]
            }

            class AnimationTextureData["TextureData"] {
                <<struct>>
                textureEntry : TextureEntry
                uvMap : UVMap             
            }

            class AnimationInstance["Instance"] {
                <<struct>>
                animationID : string
                spriteID : uint64
                frameIndex : int
                frameChangeDelta : float
            }

            class Config {
                <<struct>>
                string texturePath
                
                int textureNumColumns
                int textureNumRows

                int startColumn
                int stopColumn

                int startRow
                int stopRow

                Direction direction

                int defaultFPS

                bool reverseAnimation
                bool pingPongAnimation
            }

            class AnimationSystem["System"] {
                <<class>>
                System()
                ~System()

                +manager : AnimationManager
                +engine : Engine
            }

            class AnimationManager["Manager"] {
                <<class>>
                Manager(TextureManager &textureManager)
                ~Manager()

                +registerAnimation(string animationID, Config config) bool
                +playSingleAnimation(uint64 spriteID, string animationID) bool
                +playSingleAnimation(uint64 spriteID, string animationID, int animationFPS) bool
                +playLoopedAnimation(uint64 spriteID, string animationID) bool
                +playLoopedAnimation(uint64 spriteID, string animationID, int animationFPS) bool
                +stopLoopedAnimation(uint64 spriteID, string animationID) bool
                +getTextureData(uint64 spriteID) TextureData

                -registrationMap : unordered_map[string, Data]
                -instanceList : vector[Instance]
                -instanceMap : unordered_map[spriteID, int]
                -engine : EnginePtr
            }

            class AnimationEngine["Engine"] {
                <<class>>
                Engine() 
                ~Engine() 

                +update(double dt) void

                -manager : ManagerPtr
            }
    }


    AnimationManager --> TextureManager : Requires
    AnimationManager --> AnimationEngine : Requires
    AnimationEngine --> AnimationManager : Requires

    %%SpriteManager --> SpriteEngine : Requires
    %%SpriteEngine --> SpriteManager : Requires
    
    Config ..> Direction : Uses type
    AnimationData "1" *-- "*" CommonUVMap : Owns
    AnimationData ..> Config : Uses type
    AnimationData ..> TextureEntry : Uses type
    AnimationTextureData ..> CommonUVMap : Uses type
    AnimationManager ..> AnimationTextureData : Uses type
    AnimationTextureData ..> TextureEntry : Uses type

    AnimationManager "1" *-- "*" AnimationData : Owns
    AnimationManager "1" *-- "*" AnimationInstance : Owns

    AnimationSystem "1" *-- "1" AnimationManager : Owns
    AnimationSystem "1" *-- "1" AnimationEngine : Owns

    EnemySystem "1" *-- "1" EnemyManager : Owns
    EnemySystem "1" *-- "1" EnemyEngine : Owns

    %%SpriteSystem "1" *-- "1" SpriteManager : Owns
    %%SpriteSystem "1" *-- "1" SpriteEngine : Owns

    TextureManager "1" *-- "*" TextureEntry : Owns

    %%SpriteManager "1" *-- "*" SpriteInstance : Owns
    SpriteSystem "1" *-- "*" SpriteInstance : Owns

    %%SpriteEngine --> AnimationManager : Requires
    SpriteSystem --> AnimationManager : Requires

    %%note for SpriteManager "The vector owns the memory, the map hold indices for the vector"
    note for AnimationManager "The vector owns the memory, the map hold indices for the vector"

    %%note for SpriteEngine "Draw method requires cameraPos for culling"
    %%note for SpriteEngine "How does collision for player work??? We need way to lower loop calls"
```