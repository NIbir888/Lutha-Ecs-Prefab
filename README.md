# Lutha Ecs Prefab

The **Lutha (Base Player) Variant** prefab for ECS scenes.

## What is included

```text
Lutha Ecs Prefab/
  Lutha (Base Player) Variant.prefab
  Lutha (Base Player) Variant.prefab.meta
```

The original `.meta` is preserved so the prefab's GUID remains intact.

## Dependencies (NOT included)

This variant is a derived prefab and references assets the consumer must already have in their project:

```text
Lutha_RIG.fbx                 (the character rig)
Idle.anim                     (animation clips)
Axe/LuthaAXE.fbx              (weapon model)
Lutha Timeline/Movement/Timeline.playable
Lutha Timeline/Primary Attacks/LLTimeline.playable
Lutha Timeline/Primary Attacks/LTimeline.playable
Lutha Timeline/Primary Attacks/LLLTimeline.playable
Lutha Timeline/Primary Attacks/LLLLTimeline.playable
Axe_Combo_TL.playable
```

Plus 6 additional GUID references that currently do not resolve in this
project — those likely need the same Lutha character package the user has.

## Install

In the consumer project's `Packages/manifest.json`:

```json
"com.vex.luthaecsprefab": "https://github.com/NIbir888/Lutha-Ecs-Prefab.git"
```

## License

Internal package, redistribution at your own discretion.
