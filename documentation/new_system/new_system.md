# System Diagram: Animation, Sprite

## Summary
TODO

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

## System Class Diagram

``` mermaid

---
config:
    theme: classic
---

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

        class EnemyInstance["Instance"] {
            direction : Direction
            spriteList : vector[uint64]
        }
        
        class EnemySystem["System"] {
            <<class>>
            System()
            ~System()
        }

    }

    namespace sprite {
        class SpriteConfig["Config"] {
            <<struct>>
            id : uint64
            opacity : float
            pos : Vec2f
            rotation : float
            size : Vec2f
            layer: uint8
        }

        class SpriteInstance["Instance"] {
            <<struct>>
            id : uint64
            opacity : float
            pos : Vec2f
            rotation : float
            size : Vec2f
            layer: uint8
        }

        class SpriteSystem["System"] {
            <<class>>
            System(animation::system&)
            ~System()

            +createSprite(Config config) uint64
            +removeSprite(uint64 id) bool
            
            +update(double dt) void
            +draw(Vec2f cameraPos) void

            +saveToDiskAsync() bool
            +loadFromDiskAsync() bool

            -spriteMap : unordered_set[int]
            -spriteList : vector[Instance]

            -animationSystem : animation::system (Ptr)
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

        class CommonDirection["Direction"] {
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
    }

    namespace animation {

        class AnimationData["Data"] {
            <<struct>>
            config : Config
            textureEntry : TextureEntry
            frameData : vector[UVMap]
        }

        class AnimationInstance["Instance"] {
            <<struct>>
            animationID : string
            spriteID : uint64
            state : State
            frameIndex : int
            frameChangeDelta : double
            animationsQueued : int
            animationFPS : int
        }

        class AnimationConfig["Config"] {
            <<struct>>
            texturePath : string
            
            textureNumColumns : int
            textureNumRows : int

            startColumn : int
            stopColumn : int

            startRow : int
            stopRow : int

            direction : Direction

            defaultFPS : int

            reverseAnimation : bool
            pingPongAnimation : bool
        }

        class AnimationState["State"] {
            <<enum>>
            IDLE,
            PLAYING,
            LOOPED
        }

        class AnimationSystem["System"] {
            <<class>>
            System()
            ~System()

            +loadConfig() bool
            +registerAnimation(string animationID, Config config) bool  
            +createInstance(uint64 spriteID, animationID) bool
            +removeInstance(uint64 spriteID) bool    
            +playSingleAnimation(uint64 spriteID, string animationID) bool
            +playSingleAnimation(uint64 spriteID, string animationID, int animationFPS) bool
            +playLoopedAnimation(uint64 spriteID, string animationID) bool
            +playLoopedAnimation(uint64 spriteID, string animationID, int animationFPS) bool
            +stopLoopedAnimation(uint64 spriteID, string animationID) bool
            +getTextureData(uint64 spriteID) UVMap

            +update(double dt) void

            -registrationMap : unordered_map[string, Data]
            -instanceList : vector[Instance]
            -instanceMap : unordered_map[spriteID, int]
            -textureList : vector[TextureEntry]
        }
    }


    AnimationSystem --> TextureManager : Requires

    AnimationConfig ..> CommonDirection : Uses type
    AnimationData "1" *-- "*" CommonUVMap : Owns
    AnimationData "1" *-- "1" AnimationConfig : Owns
    AnimationData ..> TextureEntry : Uses type

    AnimationSystem "1" *-- "*" AnimationData : Owns
    AnimationSystem "1" *-- "*" AnimationInstance : Owns

    TextureManager "1" *-- "*" TextureEntry : Owns

    SpriteSystem "1" *-- "*" SpriteInstance : Owns

    SpriteSystem --> AnimationSystem : Requires

    EnemyInstance "1" *-- "*" SpriteInstance : Composes

    EnemySystem --> SpriteSystem : Requires

    note for AnimationSystem "Play animation methods are responsible for creating an instance if one does not exist. <br/> However, removeInstance method must be called to remove it. We can either do an automatic cleanup, or manual cleanup from the user."

    note for AnimationSystem "loadConfig reads the TOML file containing animation registrations"
```

# Animation System

## Memory Flow Chart
``` mermaid
flowchart LR
    Register["registerAnimation()"]
    PlaySingle["playSingleAnimation()"]
    PlayLooped["playLoopedAnimation()"]
    StopLooped["stopLoopedAnimation()"]
    Update["update()"]
    GetTexture["getTextureData()"]

    RegistrationMap@{ shape: das, label: "registrationMap" }
    InstanceMap@{ shape: das, label: "instanceMap" }
    InstanceList@{ shape: bow-rect, label: "instanceList" }

    Register --> RegistrationMap

    PlaySingle --> InstanceMap
    PlayLooped --> InstanceMap
    StopLooped --> InstanceMap

    InstanceMap --> InstanceList

    Update --> InstanceList
    Update --> RegistrationMap

    GetTexture --> InstanceMap
    GetTexture --> RegistrationMap
```

## Update Method Flowchart
``` mermaid
flowchart TD
    Update["update()"]

    TimeElapsed{"Has 1/60 second elapsed?"}
    ForEach{"For each instance in instanceList"}
    RegistrationMap@{ shape: das, label: "registrationMap" }
    DataFound{"Was animation data found?"}
    HasQueued{"Is instanceState set to PLAYING or LOOPED"}
    FrameElapsed{"Is frameChangeDelta greater than<br/>1000.0f / animationFPS?"}
    ResetIndex["Set animationIndex to 0"]
    IncrementIndex["Increase animationIndex by 1"]
    Continue["Continue"]
    MaxFrame["Is frameIndex >= frameData.size()"]
    ResetFrameDelta["Set frameChangeDelta to 0"]

    Update --> TimeElapsed
    TimeElapsed -->|Yes| ForEach
    ForEach -->|Do| RegistrationMap
    RegistrationMap --> DataFound

    DataFound -->|Yes| HasQueued
    DataFound -->|No| Continue

    HasQueued -->|Yes| FrameElapsed
    HasQueued -->|No| Continue

    FrameElapsed --> |Yes| MaxFrame
    FrameElapsed --> |No| Continue

    MaxFrame --> |Yes| ResetIndex
    MaxFrame --> |No| IncrementIndex

    IncrementIndex --> ResetFrameDelta
    ResetIndex --> ResetFrameDelta

    ResetFrameDelta --> Continue

    Continue --> ForEach
```

## PlaySingleAnimation Method Flowchart
``` mermaid
flowchart TD
    Play["playSingleAnimation(spriteID, animationID, optional FPS)"]
    RegistrationMap@{ shape: das, label: "registrationMap" }
    InstanceMap@{ shape: das, label: "instanceMap" }

    Play --> RegistrationMap --> AnimationFound{"Does animationID exist?"}
    AnimationFound -->|No| ReturnFalse["Return false"]
    AnimationFound -->|Yes| InstanceMap --> InstanceFound{"Does spriteID have an instance?"}
    InstanceFound -->|Yes| IDMatch{"Does the instance use this animationID?"}
    InstanceFound -->|No| CreateInstance["Call createInstance(spriteID, animationID)"]
    IDMatch -->|No| CreateInstance
    CreateInstance --> Created{"Did createInstance succeed?"}
    Created -->|No| ReturnFalse
    Created -->|Yes| FPSProvided
    IDMatch -->|Yes| FPSProvided{"Was an FPS supplied?"}

    FPSProvided -->|Yes| SetFPS["Store the supplied FPS in instance.animationFPS"] --> Reverse
    FPSProvided -->|No| Reverse{"Is config.reverseAnimation enabled?"}
    Reverse -->|Yes| LastFrame["Set frameIndex to the last frame"] --> SetPlaying
    Reverse -->|No| FirstFrame["Set frameIndex to 0"] --> SetPlaying
    SetPlaying["Reset frameChangeDelta to 0 and set state to PLAYING"] --> ReturnTrue["Return true"]
```

While the instance is `PLAYING`, `update()` uses `instance.animationFPS` to time each frame. It advances toward the last frame for forward playback or toward frame `0` for reverse playback, then sets the instance to `IDLE` after the final frame has elapsed. The `pingPongAnimation` setting applies only to looped playback.

## CreateInstance Method Flowchart
``` mermaid
flowchart TD

%% Data Structures %%
registrationMap@{ shape: das, label: "registrationMap" }
instanceMap@{ shape: das, label: "instanceMap" }
instanceList@{ shape: bow-rect, label: "instanceList" }

createInstance["`createInstance(**spriteID**, **animationID**)`"]

returnFalse["`return **false**`"]
returnTrue["`return **true**`"]

override["`Override existing instance with values from animationID lookup`"]
create["`Create new instance from values from animationID lookup`"]

createInstance --> registrationMap --> animationFound{"Does animationID exist in registration map?"}
animationFound --> |Yes| instanceMap --> instanceFound{"Does instance exist in instance map?"}
animationFound --> |No| returnFalse

instanceFound --> |Yes| override
instanceFound --> |No| create

override --> returnTrue
create --> returnTrue
```

## Old Chart remove later
``` mermaid
flowchart LR
    Start(("Program Start"))

    registerAnimation(["`registerAnimation`"])                              
    playSingleAnimation(["`playSingleAnimation`"])
    playLoopedAnimation(["`playLoopedAnimation`"])
    stopLoopedAnimation(["`stopLoopedAnimation`"])
    getTextureData(["`getTextureData`"])

    %% Update %%
    instanceList0@{ shape: bow-rect, label: "instanceList" }
    instanceMap0@{ shape: das, label: "instanceMap" }
    registrationMap0@{ shape: das, label: "registrationMap" }

    %% Get Texture Data %%
    instanceList1@{ shape: bow-rect, label: "instanceList" }
    instanceMap1@{ shape: das, label: "instanceMap" }
    registrationMap1@{ shape: das, label: "registrationMap" }

    %% Register Animation %%
    registrationMap2@{ shape: das, label: "registrationMap" }

    %% Play Looped Animation %%
    instanceMap3@{ shape: das, label: "instanceMap" }
    instanceList3@{ shape: bow-rect, label: "instanceList" }

    %% Play Single Animation %%
    instanceMap4@{ shape: das, label: "instanceMap" }
    instanceList4@{ shape: bow-rect, label: "instanceList" }

    %% UPDATE %%
    update(["`update`"])

    update --> update_cond{1/60s elapsed?}
    update_cond --> |yes| update_for_each{"`For each **instance** in **instanceList**`"}
    update_for_each --> |do| registrationMap0
    registrationMap0 --> update_cond{"was data found?"}
    update_cond --> |yes| update_cond2{"Is instance.animationsQueued > 0?"}
    update_cond --> |no| update_return["return"]
    update_cond2 --> |yes| update_cond3{"Is instance.frameChangeDelta > 1000.0f / config.animationFPS"}
    update_cond2 --> |no| update_set_zero["Set instance.animationIndex to 0"] --> update_return

    %% GET TEXTURE DATA %%
    getTextureData --> |"query index using spriteID"| instanceMap1
    instanceMap1 --> |"query instance using index"| instanceList1
    instanceList1 --> |"query registration using instance.animationID"| registrationMap
    registrationMap --> returnTextureData["return Data.frameData[instance.frameIndex]"]

    %% REGISTER ANIMATION %%
    registerAnimation --> buildData["Build data struct <br/> get textureID from texture manager using texturePath in config"]
    buildData --> buildUVMap["build UV map"]
    buildUVMap --> |"store data"| registrationMap2

    %% PLAY LOOPED ANIMATION %%
    playLoopedAnimation --> |"query index using spriteID"| instanceMap3
    instanceMap3 --> la_cond{"Was index found?"}
    
    la_cond --> |"yes"| instanceList3
    la_cond --> |"no"| return_false["return false"]

    instanceList3 --> la_work["Set instance.animationsQueued to max of int"]
    la_work --> return_true["return true"]

    %% PLAY SINGLE ANIMATION %%
    playSingleAnimation --> |"query index using spriteID"| instanceMap4
    instanceMap4 --> la_cond2{"Was index found?"}
    
    la_cond2 --> |"yes"| instanceList4
    la_cond2 --> |"no"| return_false2["return false"]

    instanceList4 --> la_work2["Set instance.animationsQueued to 1"]
    la_work2 --> return_true2["return true"]
    
```

# Sprite System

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
