---
tagline: Shows the effect range of the area action you just used as a marker in the game.
summary: ActionEffectRange is a free, unofficial Dalamud plugin for Final Fantasy XIV. It draws the area your AoE action just covered, as a supplement to the game's own effects.
---

## features

- **Effect range overlay:** After you use an AoE action, its area is drawn where it landed, as circle, cone, line, donut or cross.
- **Beneficial and harmful colours:** Healing and support actions and damaging actions are drawn in their own colours, each switchable on its own.
- **Pets and ground targets:** Actions of your pet, your summoned companions and ground-targeted actions can be drawn as well.
- **Casting preview:** While you cast an AoE action, its range can be shown until the cast ends, in PvE areas.
- **Adjustable style:** Outline thickness, fill opacity, smoothness, delay and display time are configurable, and large AoEs can be drawn as ring only or skipped.
- **Per-action fixes:** A blacklist and custom AoE types and cone angles let you correct the drawing of single actions.

## details

ActionEffectRange is a free, unofficial third-party plugin for the Dalamud plugin framework and is not affiliated with Square Enix. It is a fork of the plugin by yomishino and is maintained to keep it working with current Dalamud versions.

The shapes are drawn on an overlay without knowledge of the terrain, so depending on the ground and the camera angle they can look distorted or seem to float in the air. Small deviations from network latency cannot be avoided.

Some data, such as cone angles, is not stored in the game client and has to be determined by hand. After a game update new or changed actions can be drawn wrongly until the data is updated; the advanced options let you fix a single action yourself.

## install

1. Add this custom repository to Dalamud's experimental plugin sources:

```
https://raw.githubusercontent.com/RenNagasaki/MyDalamudPlugins/master/pluginmaster.json
```

2. Search for ActionEffectRange in the Dalamud plugin installer and install it.
3. Open the settings at any time with `/actioneffectrange`.

## requirements

- Final Fantasy XIV with XIVLauncher and Dalamud
