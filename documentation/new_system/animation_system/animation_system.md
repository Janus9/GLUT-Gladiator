# Animation System

The Animation System registers reusable sprite-sheet clips and tracks the frame displayed by each bound sprite. See the [shared class diagram](../new_system.md) and [agent reference](agent.md).

## API Reference

### Startup and registration

| Method | Inputs and result | Implementation outline |
| --- | --- | --- |
| `System()` | Creates the animation system. | Initialize the registry and instance storage. The system uses texture metadata from `TextureManager`. The UML leaves the exact wiring open. |
| `~System()` | Destroys the animation system. | Release registration and playback storage. `TextureManager` manages the OpenGL textures. |
| `bool loadConfig()` | Reads the animation registration TOML. `true` indicates a successful load. | Parse the clip IDs and config fields, then pass the definitions through registration. Report file, parse, or registration failures. The file path and partial-load behavior still need to be specified. |
| `bool registerAnimation(string animationID, Config config)` | Registers a reusable clip. `true` indicates the clip is available by ID. | Resolve the texture through `TextureManager`, validate the grid, frame range, and positive default FPS, then generate the frame UVs and store the resulting `Data`. A missing texture or invalid config fails registration. Duplicate-ID handling and frame traversal order still need to be specified. |

### Instance lifecycle

| Method | Inputs and result | Implementation outline |
| --- | --- | --- |
| `bool createInstance(uint64_t spriteID, string animationID)` | Binds a registered clip to a sprite. Returns `false` for an unknown clip. | Look up the registration first. Initialize the binding from its data and set `cyclesCompleted` to zero. Replace the existing vector entry in place, or append and insert its index into `instanceMap`. Play and show-frame calls set their own final playback state. |
| `bool removeInstance(uint64_t spriteID)` | Returns `true` after removing the binding, or `false` if the sprite has no instance. | Look up the vector index. Use swap-and-pop and repair the moved sprite's index, then erase the removed sprite's map entry. |

### Playing clips

#### `playSingleAnimation()`

```cpp
bool playSingleAnimation(uint64_t spriteID, string animationID);
bool playSingleAnimation(uint64_t spriteID, string animationID, int animationFPS);
```

Restarts the clip as a one-shot. Returns `false` for an unknown clip, nonpositive FPS override, or failed binding.

Validate first, then create or replace the binding as needed. Start at the first frame for forward playback or the last frame for reverse playback. Reset the timer and cycle counter and set state to `PLAYING`. Hold the final playback frame in `IDLE` after it elapses.

#### `playLoopedAnimation()`

```cpp
bool playLoopedAnimation(uint64_t spriteID, string animationID);
bool playLoopedAnimation(uint64_t spriteID, string animationID, int animationFPS);
```

Restarts the clip as a loop. Uses the same return rules as single playback.

Use the same initialization as single playback and set state to `LOOPED`. At the boundary, wrap in the playback direction or bounce if ping-pong is enabled.

For the play overloads, a supplied FPS is stored on the instance. With no override, an existing instance keeps its FPS and a new one starts with the clip's default.

### Displaying still frames

| Method | Inputs and result | Implementation outline |
| --- | --- | --- |
| `bool showFrame(uint64_t spriteID, int frameIndex)` | Displays a zero-based frame of the currently bound clip. Returns `false` if the instance or registration is missing or the index is out of range. | Resolve the instance and its registration before changing anything. Set the index, clear the timer, and enter `IDLE`. |
| `bool showFrame(uint64_t spriteID, string animationID, int frameIndex)` | Displays a zero-based frame of a named clip. Returns `false` for an unknown clip, invalid index, or failed binding. | Validate the clip and frame before creating or replacing the binding. Keep an existing instance's FPS or use the clip default for a new instance. Set the index, clear the timer, and enter `IDLE`. |

### Querying and advancing playback

| Method | Inputs and result | Implementation outline |
| --- | --- | --- |
| `bool getPlaybackStatus(uint64_t spriteID, PlaybackStatus& outStatus)` | Returns `true` and fills the caller's status. Returns `false` and leaves it untouched if there is no instance. | Look up the sprite's vector index and copy `state` and `cyclesCompleted`. |
| `UVMap getTextureData(uint64_t spriteID)` | Returns the current frame's UV rectangle for rendering. | Resolve the instance by sprite ID, then the registration by animation ID, and read `frameData[frameIndex]`. The UML still needs a failure contract for a missing binding or registration and a way for the renderer to obtain the corresponding texture handle. |
| `void update(double dt)` | Advances active playback using elapsed seconds. | Skip `IDLE` instances. Add `dt` to each active instance's timer and consume complete frame durations at `1.0 / instance.animationFPS`. Retain leftover time, count completed loops, and leave a finished one-shot in `IDLE`. |

## Flowcharts

## Memory Flow Chart

Arrows show the direction data moves. `r` points from the store to the method, `w` points from the method to the store, and `r/w` points both ways. For example, `createInstance <--|r|-- registrationMap` means `createInstance()` only reads from `registrationMap`.

``` mermaid
flowchart LR
    Lifecycle["System() / ~System()"]
    LoadConfig["loadConfig()"]
    Register["registerAnimation()"]
    CreateInstance["createInstance()"]
    RemoveInstance["removeInstance()"]
    PlaySingle["playSingleAnimation()<br/>Both overloads"]
    PlayLooped["playLoopedAnimation()<br/>Both overloads"]
    ShowBound["showFrame(spriteID, frameIndex)"]
    ShowExplicit["showFrame(spriteID, animationID, frameIndex)"]
    GetStatus["getPlaybackStatus()"]
    GetTexture["getTextureData()"]
    Update["update()"]

    RegistrationMap@{ shape: das, label: "registrationMap" }
    InstanceMap@{ shape: das, label: "instanceMap" }
    InstanceList@{ shape: bow-rect, label: "instanceList" }

    Lifecycle -->|w| RegistrationMap
    Lifecycle -->|w| InstanceMap
    Lifecycle -->|w| InstanceList

    LoadConfig -->|w| RegistrationMap
    Register -->|w| RegistrationMap

    RegistrationMap -->|r| CreateInstance
    CreateInstance <-->|r/w| InstanceMap
    CreateInstance <-->|r/w| InstanceList

    RemoveInstance <-->|r/w| InstanceMap
    RemoveInstance <-->|r/w| InstanceList

    RegistrationMap -->|r| PlaySingle
    PlaySingle <-->|r/w| InstanceMap
    PlaySingle <-->|r/w| InstanceList

    RegistrationMap -->|r| PlayLooped
    PlayLooped <-->|r/w| InstanceMap
    PlayLooped <-->|r/w| InstanceList

    InstanceMap -->|r| ShowBound
    RegistrationMap -->|r| ShowBound
    ShowBound <-->|r/w| InstanceList

    RegistrationMap -->|r| ShowExplicit
    ShowExplicit <-->|r/w| InstanceMap
    ShowExplicit <-->|r/w| InstanceList

    InstanceMap -->|r| GetStatus
    InstanceList -->|r| GetStatus

    RegistrationMap -->|r| GetTexture
    InstanceMap -->|r| GetTexture
    InstanceList -->|r| GetTexture

    RegistrationMap -->|r| Update
    Update <-->|r/w| InstanceList
```

`loadConfig()` writes through `registerAnimation()`. A play call or the explicit-ID `showFrame()` writes to `instanceMap` only when it adds an instance. `update()` walks `instanceList` directly.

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

## RemoveInstance Method Flowchart

``` mermaid
flowchart TD
    Remove["removeInstance(spriteID)"]
    InstanceMap@{ shape: das, label: "instanceMap" }

    Remove --> InstanceMap --> Found{"Is spriteID in instanceMap?"}
    Found -->|No| ReturnFalse["Return false"]
    Found -->|Yes| ReadIndices["Read index from instanceMap<br/>Set lastIndex to instanceList.size() - 1"]
    ReadIndices --> IsLast{"Is index equal to lastIndex?"}
    IsLast -->|No| Swap["Swap instanceList[index] with instanceList[lastIndex]"]
    Swap --> UpdateMap["Set the moved sprite's entry in instanceMap to index"] --> Pop
    IsLast -->|Yes| Pop["Call instanceList.pop_back()"]
    Pop --> Erase["Erase spriteID from instanceMap"] --> ReturnTrue["Return true"]
```

`removeInstance()` uses **swap-and-pop**. When removing an instance from the middle of the vector, the last live instance fills the gap. Only that surviving sprite's index needs to change.
