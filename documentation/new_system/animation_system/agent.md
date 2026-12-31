# Animation System Agent Reference

Use the [API and flowcharts](animation_system.md) and [shared UML](../new_system.md) together.

- `registrationMap` owns reusable TOML-backed clip definitions and frame UVs. `TextureManager` owns the OpenGL resources.
- `instanceList` owns dense playback records. `instanceMap` maps sprite IDs to vector indices. Keep the index map synchronized on insert and swap-and-pop removal.
- At most one animation instance is bound to each sprite. Each instance owns its FPS and uses elapsed seconds. Successful play calls restart playback and clear the frame timer and cycle counter.
- `PLAYING` finishes in `IDLE` on its terminal frame. `LOOPED` wraps or ping-pongs. `cyclesCompleted` is a 32-bit count of completed loops, with one increment per ping-pong round trip.
- Validate requests before replacing playback. `showFrame` pins a zero-based frame in `IDLE`. Status queries use a `bool` and a caller-owned output reference.
- Gameplay owns transition policy. Animation playback is runtime-only in the current design.
