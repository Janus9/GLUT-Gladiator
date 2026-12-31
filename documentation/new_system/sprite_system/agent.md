# Sprite System Agent Reference

Use the [API and flowcharts](sprite_system.md) and [shared UML](../new_system.md) together.

- The Sprite System owns visual instances. `Config` is creation input, and `Instance` adds the system-assigned ID. Enemies store IDs.
- Create IDs with a standard C++ 64-bit random generator and reserve them in a hash set. Include unloaded sprites that still belong to the world. Preserve IDs on load so saved references stay valid.
- Copy position, size, and layer. Clamp opacity to the unit interval and use zero for NaN. Canonicalize rotation to zero for NaN and values outside `[0°, 360°)`.
- Rendering resolves the frame through the Animation System and batches by texture within layer order. The texture lookup contract and batching layout are open.
- The reservation set gives membership only. Dense removal needs a separate index or a change to the lookup design. The disk format, async completion contract, and animation cleanup owner are open.
