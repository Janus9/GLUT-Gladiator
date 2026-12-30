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
            frameStep : int
            frameChangeDelta : double
            cyclesCompleted : uint32_t
            animationsQueued : int
            animationFPS : int
        }

        class AnimationPlaybackStatus["PlaybackStatus"] {
            <<struct>>
            state : State
            cyclesCompleted : uint32_t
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
            +showFrame(uint64_t spriteID, int frameIndex) bool
            +showFrame(uint64_t spriteID, string animationID, int frameIndex) bool
            +getPlaybackStatus(uint64 spriteID, PlaybackStatus& outStatus) bool
            +getTextureData(uint64 spriteID) UVMap

            +update(double dt) void

            -registrationMap : unordered_map[string, Data]
            -instanceList : vector[Instance]
            -instanceMap : unordered_map[spriteID, int]
            -textureList : vector[TextureEntry]
        }
        %% AnimationSystem : +stopLoopedAnimation(uint64 spriteID, string animationID) bool
    }


    AnimationSystem ..> TextureManager : Looks up textures

    AnimationData "1" *-- "0..*" CommonUVMap
    AnimationData "1" *-- "1" AnimationConfig

    AnimationSystem "1" *-- "0..*" AnimationData
    AnimationSystem "1" *-- "0..*" AnimationInstance

    TextureManager "1" *-- "*" TextureEntry : Owns

    SpriteSystem "1" *-- "*" SpriteInstance : Owns

    SpriteSystem --> AnimationSystem : Requires

    EnemyInstance "1" *-- "*" SpriteInstance : Composes

    EnemySystem --> SpriteSystem : Requires

    note for AnimationSystem "Play animation methods are responsible for creating an instance if one does not exist. <br/> However, removeInstance method must be called to remove it. We can either do an automatic cleanup, or manual cleanup from the user."

    note for AnimationSystem "loadConfig reads the TOML file containing animation registrations"

    note for AnimationData "textureEntry stores a copy of the texture metadata.<br/>TextureManager manages the OpenGL texture lifetime."

    note for AnimationPlaybackStatus "cyclesCompleted counts loops since the last successful play call.<br/>It resets to 0 on play, then increments on each wrap or full ping-pong round trip.<br/>A one-frame loop counts each elapsed frame duration. A one-shot finishes in IDLE."
```

# Animation System

## Memory Flow Chart
``` mermaid
flowchart LR
    Register["registerAnimation()"]
    PlaySingle["playSingleAnimation()"]
    PlayLooped["playLoopedAnimation()"]
    Update["update()"]
    GetTexture["getTextureData()"]

    RegistrationMap@{ shape: das, label: "registrationMap" }
    InstanceMap@{ shape: das, label: "instanceMap" }
    InstanceList@{ shape: bow-rect, label: "instanceList" }

    Register --> RegistrationMap

    PlaySingle --> InstanceMap
    PlayLooped --> InstanceMap

    InstanceMap --> InstanceList

    Update --> InstanceList
    Update --> RegistrationMap

    GetTexture --> InstanceMap
    GetTexture --> RegistrationMap
```

## Update Method Flowchart
``` mermaid
flowchart TD
    Update["update(dt), with dt in seconds"]
    RegistrationMap@{ shape: das, label: "registrationMap" }

    Update --> NextInstance{"Is there another instance?"}
    NextInstance -->|No| Done["Return"]
    NextInstance -->|Yes| Active{"Is state PLAYING or LOOPED?"}
    Active -->|No| NextInstance
    Active -->|Yes| RegistrationMap --> DataFound{"Was animation data found?"}
    DataFound -->|No| NextInstance
    DataFound -->|Yes| Accumulate["Add dt to frameChangeDelta<br/>Set frameDuration to 1.0 / instance.animationFPS"]
    Accumulate --> FrameElapsed{"Has frameChangeDelta reached frameDuration?"}
    FrameElapsed -->|No| NextInstance
    FrameElapsed -->|Yes| NextFrame["Subtract frameDuration from frameChangeDelta<br/>Set nextFrame to frameIndex + frameStep"]
    NextFrame --> InBounds{"Is nextFrame within the clip?"}
    InBounds -->|Yes| Advance["Set frameIndex to nextFrame"] --> ReturnedToStart
    InBounds -->|No| Single{"Is state PLAYING?"}
    Single -->|Yes| Finish["Set state to IDLE and clear frameChangeDelta<br/>Keep the current frame"] --> NextInstance
    Single -->|No| PingPong{"Is ping-pong enabled with more than one frame?"}
    PingPong -->|Yes| Bounce["Negate frameStep and add it to frameIndex"] --> ReturnedToStart
    ReturnedToStart{"Did a LOOPED ping-pong clip return to its starting frame?"}
    ReturnedToStart -->|No| FrameElapsed
    ReturnedToStart -->|Yes| CountCycle["Increment cyclesCompleted"] --> FrameElapsed
    PingPong -->|No| Wrap["Wrap to frame 0 when stepping forward<br/>or to the last frame when stepping backward"] --> CountCycle
```

## PlaySingleAnimation Method Flowchart
``` mermaid
flowchart TD
    Play["playSingleAnimation(spriteID, animationID, optional FPS)"]
    RegistrationMap@{ shape: das, label: "registrationMap" }
    InstanceMap@{ shape: das, label: "instanceMap" }

    Play --> RegistrationMap --> AnimationFound{"Does animationID exist?"}
    AnimationFound -->|No| ReturnFalse["Return false"]
    AnimationFound -->|Yes| ValidFPS{"Is FPS omitted or positive?"}
    ValidFPS -->|No| ReturnFalse
    ValidFPS -->|Yes| InstanceMap --> InstanceFound{"Does spriteID have an instance?"}
    InstanceFound -->|Yes| IDMatch{"Does the instance use this animationID?"}
    InstanceFound -->|No| CreateInstance["Call createInstance(spriteID, animationID)<br/>Retain the previous instance FPS if replacing a clip"]
    IDMatch -->|No| CreateInstance
    CreateInstance --> Created{"Did createInstance succeed?"}
    Created -->|No| ReturnFalse
    Created -->|Yes| FPSProvided
    IDMatch -->|Yes| FPSProvided{"Was an FPS supplied?"}

    FPSProvided -->|Yes| SetFPS["Store the supplied FPS in instance.animationFPS"] --> Reverse
    FPSProvided -->|No| Reverse{"Is config.reverseAnimation enabled?"}
    Reverse -->|Yes| LastFrame["Set frameIndex to the last frame and frameStep to -1"] --> SetPlaying
    Reverse -->|No| FirstFrame["Set frameIndex to 0 and frameStep to +1"] --> SetPlaying
    SetPlaying["Clear frameChangeDelta and cyclesCompleted<br/>Set state to PLAYING"] --> ReturnTrue["Return true"]
```

While the instance is `PLAYING`, `update()` uses `instance.animationFPS` to time each frame. It advances toward the last frame for forward playback or toward frame `0` for reverse playback, then sets the instance to `IDLE` after the final frame has elapsed. The `pingPongAnimation` setting applies only to looped playback.

## PlayLoopedAnimation Method Flowchart
``` mermaid
flowchart TD
    Play["playLoopedAnimation(spriteID, animationID, optional FPS)"]
    RegistrationMap@{ shape: das, label: "registrationMap" }
    InstanceMap@{ shape: das, label: "instanceMap" }

    Play --> RegistrationMap --> AnimationFound{"Does animationID exist?"}
    AnimationFound -->|No| ReturnFalse["Return false"]
    AnimationFound -->|Yes| ValidFPS{"Is FPS omitted or positive?"}
    ValidFPS -->|No| ReturnFalse
    ValidFPS -->|Yes| InstanceMap --> InstanceFound{"Does spriteID have an instance?"}
    InstanceFound -->|Yes| IDMatch{"Does the instance use this animationID?"}
    InstanceFound -->|No| CreateInstance["Call createInstance(spriteID, animationID)<br/>Retain the previous instance FPS if replacing a clip"]
    IDMatch -->|No| CreateInstance
    CreateInstance --> Created{"Did createInstance succeed?"}
    Created -->|No| ReturnFalse
    Created -->|Yes| FPSProvided
    IDMatch -->|Yes| FPSProvided{"Was an FPS supplied?"}

    FPSProvided -->|Yes| SetFPS["Store the supplied FPS in instance.animationFPS"] --> Reverse
    FPSProvided -->|No| Reverse{"Is config.reverseAnimation enabled?"}
    Reverse -->|Yes| LastFrame["Set frameIndex to the last frame and frameStep to -1"] --> SetLooped
    Reverse -->|No| FirstFrame["Set frameIndex to 0 and frameStep to +1"] --> SetLooped
    SetLooped["Clear frameChangeDelta and cyclesCompleted<br/>Set state to LOOPED"] --> ReturnTrue["Return true"]
```

Both play methods restart the requested clip, even when it is already playing. The FPS override applies to the instance. A new instance without an override starts with the registration's `defaultFPS`, and an existing instance keeps its FPS when the caller omits the override.

## ShowFrame Using the Bound Animation

``` mermaid
flowchart TD
    ShowFrame["showFrame(spriteID, frameIndex)"]
    InstanceMap@{ shape: das, label: "instanceMap" }
    RegistrationMap@{ shape: das, label: "registrationMap" }

    ShowFrame --> InstanceMap --> InstanceFound{"Does spriteID have an instance?"}
    InstanceFound -->|No| ReturnFalse["Return false"]
    InstanceFound -->|Yes| ReadID["Read animationID from the instance"] --> RegistrationMap
    RegistrationMap --> AnimationFound{"Does animationID exist?"}
    AnimationFound -->|No| ReturnFalse
    AnimationFound -->|Yes| ValidIndex{"Is frameIndex within the clip?"}
    ValidIndex -->|No| ReturnFalse
    ValidIndex -->|Yes| SetFrame["Set instance.frameIndex to frameIndex<br/>Clear frameChangeDelta and set state to IDLE"]
    SetFrame --> ReturnTrue["Return true"]
```

## ShowFrame Using an Explicit Animation ID

``` mermaid
flowchart TD
    ShowFrame["showFrame(spriteID, animationID, frameIndex)"]
    RegistrationMap@{ shape: das, label: "registrationMap" }
    InstanceMap@{ shape: das, label: "instanceMap" }

    ShowFrame --> RegistrationMap --> AnimationFound{"Does animationID exist?"}
    AnimationFound -->|No| ReturnFalse["Return false"]
    AnimationFound -->|Yes| ValidIndex{"Is frameIndex within the clip?"}
    ValidIndex -->|No| ReturnFalse
    ValidIndex -->|Yes| InstanceMap --> InstanceFound{"Does spriteID have an instance?"}
    InstanceFound -->|Yes| Replace["Replace the instance's animation data using animationID<br/>Keep its current animationFPS"]
    InstanceFound -->|No| Create["Create the instance using animationID<br/>Initialize animationFPS from the registration"]
    Replace --> Bound{"Did binding succeed?"}
    Create --> Bound
    Bound -->|No| ReturnFalse
    Bound -->|Yes| SetFrame["Set instance.frameIndex to frameIndex<br/>Clear frameChangeDelta and set state to IDLE"]
    SetFrame --> ReturnTrue["Return true"]
```

Both overloads accept zero-based indices within the clip. Validation happens before an instance is created or changed, so an unknown animation ID or an out-of-range index leaves playback alone. A successful call holds the selected frame in `IDLE` until another call changes it.

## Querying Playback Status

`getPlaybackStatus(spriteID, outStatus)` returns `true` and copies the instance's `state` and `cyclesCompleted` into `outStatus`. It returns `false` if the sprite has no animation instance, leaving `outStatus` untouched.

`cyclesCompleted` is a `uint32_t` loop counter. It starts at zero and resets on every successful play call. A regular loop increments it when it wraps. A ping-pong loop increments it when it returns to its starting frame after traveling in both directions. A one-frame loop increments it each time its frame duration elapses. One-shot completion is indicated by `IDLE`.

An enemy waiting for a walk cycle to finish can save the current counter and start its attack when the value changes. After the attack reaches `IDLE`, the enemy chooses its next clip.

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

override["Override existing instance with values from animationID lookup<br/>Set cyclesCompleted to 0"]
create["Create new instance from values from animationID lookup<br/>Set cyclesCompleted to 0"]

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
