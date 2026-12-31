# Sprite, Animation, and Enemy Systems

The Sprite System owns renderable sprites, the Animation System supplies their current frames, and the Enemy System controls enemy behavior and lifetime.

- [Animation System API and flowcharts](animation_system/animation_system.md)
- [Sprite System API and flowcharts](sprite_system/sprite_system.md)
- [Enemy System API and lifecycle](enemy_system/enemy_system.md)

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
            opacity : float
            pos : Vec2f
            rotation : float
            size : Vec2f
            layer: uint8
        }

        class SpriteInstance["Instance"] {
            <<struct>>
            id : uint64_t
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

            +createSprite(Config config) uint64_t
            +removeSprite(uint64_t id) bool
            
            +update(double dt) void
            +draw(Vec2f cameraPos) void

            +saveToDiskAsync() bool
            +loadFromDiskAsync() bool

            -spriteMap : unordered_set[uint64_t]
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

    TextureManager "1" *-- "0..*" TextureEntry : Owns

    SpriteSystem "1" *-- "0..*" SpriteInstance : Owns

    SpriteSystem --> AnimationSystem : Requires

    EnemyInstance "1" *-- "0..*" SpriteInstance : Composes

    EnemySystem --> SpriteSystem : Requires

    note for AnimationSystem "Play animation methods are responsible for creating an instance if one does not exist. <br/> However, removeInstance method must be called to remove it. We can either do an automatic cleanup, or manual cleanup from the user."

    note for AnimationSystem "loadConfig reads the TOML file containing animation registrations"

    note for AnimationData "textureEntry stores a copy of the texture metadata.<br/>TextureManager manages the OpenGL texture lifetime."

    note for AnimationPlaybackStatus "cyclesCompleted counts loops since the last successful play call.<br/>It resets to 0 on play, then increments on each wrap or full ping-pong round trip.<br/>A one-frame loop counts each elapsed frame duration. A one-shot finishes in IDLE."
```
