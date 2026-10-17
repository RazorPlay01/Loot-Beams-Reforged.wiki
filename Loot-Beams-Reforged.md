# Resource Packs — Creating custom beams and applying them to items

> Documentation for the **LootBeamsContinued** (`lootbeams`) resource pack system.
> **All the information in this document is verified against the project's source code and actual resources** (`src/main/resources/`, `src/main/java/com/github/razorplay/lootbeams/`). Nothing that does not exist in the code is described here.

## Table of contents

1. [What can be customized](#1-what-can-be-customized)
2. [Resource pack folder structure](#2-resource-pack-folder-structure)
3. [Ways to apply effects to items](#3-ways-to-apply-effects-to-items)
4. [Custom rarities (`custom_rarities.json`)](#4-custom-rarities-custom_raritiesjson)
5. [Selectors](#5-selectors)
6. [Textures](#6-textures)
7. [Custom shaders](#7-custom-shaders)
8. [Presets (`data/presets`)](#8-presets-datapresets)
9. [Per-item config via NBT](#9-per-item-config-via-nbt)
10. [Config key reference](#10-config-key-reference)
11. [Color modifiers](#11-color-modifiers)
12. [Complete example](#12-complete-example)

---

## 1. What can be customized

With a resource pack you can, without touching code:

- Define **custom rarities** that color the beam and name tag of specific items.
- Add new **particle textures** and **ground glow textures**.
- Add **custom shaders** for the ground glow.
- Add **presets** selectable from the mod's screen.
- Override the mod's base textures (beam, droplight, particles, glow).

You cannot (given the code's current design):

- Change the beam/droplight textures per item via config (they are fixed IDs in the code).
- Write the per-item NBT config from an in-game command (no such command exists).

---

## 2. Resource pack folder structure

```
my_pack/
├── pack.mcmeta
├── pack.png                       (optional)
└── assets/
    └── <namespace>/
        ├── custom_rarities.json                 (only read from the "lootbeams" namespace)
        ├── data/presets/<name>.json             (presets, any namespace)
        ├── textures/
        │   ├── particle/<name>.png              (particle textures)
        │   ├── ground_glow_effects/<name>.png   (ground glow textures)
        │   ├── droplight/*.png                  (droplight textures, fixed IDs)
        │   └── lootbeam/*.png                   (beam textures)
        └── shaders/core/custom/<name>.vsh + .fsh   (shaders, 1.21.11+)
                                or   <name>.json      (shaders, 1.21.1)
```

### Reference `pack.mcmeta`

The mod's example pack uses this format:

```json
{
  "pack": {
    "pack_format": 34,
    "description": "Loot beams examples",
    "supported_formats": {"min_inclusive": 16, "max_inclusive": 64},
    "min_format": 16,
    "max_format": 999
  }
}
```

> ⚠️ **Important:** shaders have a different format depending on the Minecraft version:
> - **1.21.1**: core shaders use a `.json` + `.vsh`/`.fsh`.
> - **1.21.11 and later**: shaders are compiled as part of a `RenderPipeline` and only `.vsh`/`.fsh` exist (no `.json`).

---

## 3. Ways to apply effects to items

The mod decides what to display for each item through **four** mechanisms (roughly in this order of priority):

| Route | Where it is configured | What it applies to |
|-------|------------------------|--------------------|
| **1. Per-item config (NBT)** | `lootbeams_config` NBT on the item | A specific stack |
| **2. Custom rarity (NBT)** | `custom_rarity` / `custom_rarity_id` NBT | A specific stack |
| **3. Custom rarity (selectors)** | `custom_rarities.json` | All items matching the selector |
| **4. Global config** | `config.json` (`Items` category) | All items according to filters |

- The **global config** decides which items get a beam according to `all_items`, `only_equipment`, `only_rare`, `whitelist` and `blacklist`.
- **Custom rarities** (via selectors or NBT) color the beam/name tag and can override any visual setting for those items.
- The **per-item NBT config** overrides settings for a specific item stack.

---

## 4. Custom rarities (`custom_rarities.json`)

They are read from `assets/lootbeams/custom_rarities.json` (always in the **`lootbeams`** namespace, so a resource pack **overrides** this file from the mod).

Structure (real example from the example pack, trimmed):

```json
{
  "custom_rarities": [
    {
      "id": "snowy",
      "name": "Snowy",
      "color": "#ddeeff",
      "config": {
        "particle_texture": "lootbeams:glow",
        "particle_count": 10,
        "glow_effect_texture": "lootbeams:vortex_2"
      },
      "selectors": ["%Snow", "%snow"]
    }
  ]
}
```

### Fields of each rarity

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | Yes | Unique identifier (to reference it by NBT with `custom_rarity_id`). |
| `name` | string | Yes | Displayed name. Accepts `§` formatting codes (e.g. `"§k0000 0000"`). |
| `color` | string | No | Hex color: `#RGB`, `#RRGGBB` or `#RRGGBBAA`. |
| `animated_color` | string | No | Animated color (requires **Prism**): `<speed>_<color1>_<color2>_…` (e.g. `"3_#FF0000_#FF8000_#FFFF00"`). |
| `config` | object | No | Visual settings that override the config for matching items (`snake_case` keys, see section 10). |
| `selectors` | array of string | No | List of selectors; the item matches if it satisfies **any** of them. |

> The `config` field uses the **same keys** as the JSON config (`snake_case`): `particle_texture`, `beam_height`, `glow_effect_texture`, `trails`, etc.

---

## 5. Selectors

Selectors are the mechanism for matching items to a rarity. The syntax is verified in `utils/Selectors.java`.

### Combination operators

| Operator | Meaning | Example |
|----------|---------|---------|
| `+` | **AND**: all joined selectors must match | `%ether+~%erite+~%Wart` |
| `~` | **NOT**: negates the following selector | `~%erite` |
| `*` | Matches any item | `*` |

### Selector types

| Prefix | Matches | Example |
|--------|---------|---------|
| *(no prefix)* | Exact item ID: `modid:item` or `item` (no namespace → `minecraft`) | `minecraft:nether_star`, `diamond` |
| `@` | Item namespace | `@minecraft` |
| `#` | Item's rendered color equal to the given hex | `#FF8000` |
| `!` | Vanilla rarity: `common`, `uncommon`, `rare`, `epic` | `!rare` |
| `%` | Displayed name contains the text | `%Snow` |
| `^` | Tooltip (lore, lines after the name) contains the text | `^Forged` |
| `$` | The item is in the given tag | `$minecraft:swords` |
| `&` | NBT-based match (see below) | `&rarity=epic` |

### `&` selector (NBT)

Searches the item's NBT recursively. Syntax:

- `&key` — the NBT key exists.
- `&key=value` — the key equals the value.
- `&key!=value` — not equal.
- `&key>value` / `&key<value` — numeric comparison (if the NBT value is numeric).

Example from the example pack (selector combining AND, NOT and name):

```json
"selectors": ["%ether+~%erite+~%Wart+~%Sprouts+~%Star+~%Quartz"]
```

It means: the name contains "ether" **and does not** contain "erite", "Wart", "Sprouts", "Star" or "Quartz".

---

## 6. Textures

### 6.1. Particle textures

Path: `assets/<namespace>/textures/particle/<name>.png`.

They are referenced in config with `particle_texture: "<namespace>:<name>"` (if you omit the namespace, `lootbeams` is used).

Those included with the mod by default (namespace `lootbeams`): `glow`, `fire`, `animated_fire`, `heart`, `hex`, `smoke`, `sparkle`, `sparkle_2`, `star`, `4_star`.

The example pack adds: `star_2`, `star_1`, `glow_1`, `glow_2`, `sparkle_3`, `animated_fire_particle`, `rainbow_cake_colored`, `spark_64`, etc.

- **Animation**: the standard Minecraft mechanism is used with a `.mcmeta` next to the `.png` (e.g. `animated_fire.png` + `animated_fire.png.mcmeta`).

### 6.2. Glow textures (ground glow)

Path: `assets/<namespace>/textures/ground_glow_effects/<name>.png`.

They are referenced with `glow_effect_texture: "<namespace>:<name>"`.

The mod's custom atlas (`assets/lootbeams/atlases/glow_effects.json`) uses the `ground_glow_effects` directory as its source, which is why glow textures live there (not in `textures/particle`).

Those included with the mod by default: `glow`, `glow_shaders`. The example pack adds many more (`vortex_1`, `vortex_2`, `tech_1`, `atom_1`, `energy_1`, `hex_1`, `hole_1`, `hole_2`, `spin_1`, `spiral_1`, `crack`, `e1`…`e14`, `holy_1_colored`…, `shield_1_colored`, `particles_1`, `sample`, `sample_2`, `spark_64`, etc.).

- **Animation**: `.mcmeta` (standard animation) or **split sprites** `<name>_0.png`, `<name>_1.png`, … (the code automatically detects the `<id>_<number>` pattern).
- **`_colored` suffix**: textures whose name ends in `_colored` are treated as "pre-colored" and use a different shader (see `AnimatedTexture.isColored()`).

> ⚠️ Note: `lootbeams:glow` exists both in `textures/particle/glow.png` and in `textures/ground_glow_effects/glow.png`. They are **different textures** in **different atlases** (particles use vanilla's particle atlas; glow uses the mod's own atlas).

### 6.3. Droplight and beam textures

They are **fixed IDs** in the code (`renderers/DroplightRenderer.java` and `renderers/LootBeamRenderer.java`), not configurable via config:

- Droplight: `lootbeams:textures/droplight/droplight.png`, `droplight_glow.png`, `droplight_animated.png`, `droplight_animated_base.png`.
- Beam: `lootbeams:textures/lootbeam/lootbeam.png` and `lootbeam_white.png`.

A resource pack can **override them** by providing those same IDs, but they cannot be selected per item via config. The droplight is enabled with `render_droplight_beam` and its animation with `animate_droplight_beam` (+ `droplight_beam_animation_speed`).

---

## 7. Custom shaders

They are referenced with `glow_custom_shader: "<name>"` (the value is **case-insensitive**).

Paths (depending on version):

- **1.21.11+**: `assets/<namespace>/shaders/core/custom/<name>.vsh` + `<name>.fsh`
- **1.21.1**: `assets/<namespace>/shaders/core/custom/<name>.json` (+ `.vsh`/`.fsh`)

The mod ships with: `glow_vortex`, `glow_vortex_hole`. The example pack adds `glow_overlay`, `glow_radial`.

Example (from the example pack):

```json
{ "glow_custom_shader": "glow_vortex_hole" }
```

---

## 8. Presets (`data/presets`)

Presets are read from `assets/<namespace>/data/presets/<name>.json` (the mod uses the `lootbeams` namespace; a resource pack can add its own).

A preset is a **partial config JSON**: it only needs the keys it wants to change, grouped by category.

```json
{
  "LootBeams": { "render_beam": true, "beam_radius": 1.35, "beam_height": 7.0 },
  "Particles": { "particles": true, "particle_texture": "lootbeams:glow", "particle_count": 19.0 }
}
```

- The top-level **categories** are: `LootBeams`, `GroundGlow`, `Particles`, `Items`, `Nametags`.
- The inner keys are the same `snake_case` keys as the config (section 10).
- The preset's displayed name comes from the file name (`_` are converted to spaces and it is capitalized).
- A preset can be saved/created in-game with `/lootbeams save-preset <name>`.

---

## 9. Per-item config via NBT

An item can carry its own config in the `minecraft:custom_data` component, under the `lootbeams_config` key. The inner keys are the same `snake_case` keys as the config.

It can also carry a custom rarity directly:

- `custom_rarity` (compound) with `name`, `color` and `animated_color` — inline rarity.
- `custom_rarity_id` (string) — reference to a rarity from `custom_rarities.json`.

> There is no in-game command to write this NBT; it is set externally (e.g. `/give` with NBT, datapacks or another mod).

---

## 10. Config key reference

All keys are used in `config.json`, in presets and in the rarities' `config`, always in `snake_case`. Enum and shader values are **case-insensitive** (they are stored in lowercase).

### `LootBeams` category

| Key | Type | Default | Range / values |
|-----|------|---------|----------------|
| `render_name_color` | bool | `true` | — |
| `render_rarity_color` | bool | `true` | — |
| `render_beam` | bool | `true` | — |
| `render_droplight_beam` | bool | `false` | — |
| `animate_droplight_beam` | bool | `false` | — |
| `droplight_beam_animation_speed` | float | `1.0` | 0 – 5 |
| `beam_gradient_modifiers` | list | `["-h50","+s35","-v50"]` | color modifiers (section 11) |
| `smooth_beam_size` | bool | `true` | — |
| `smooth_duration` | float | `3.0` | 0 – 100 |
| `beam_radius` | float | `0.55` | 0 – 5 |
| `min_beam_radius` | float | `0.0` | 0 – 5 |
| `beam_height` | float | `3.0` | 0 – 24 |
| `min_beam_height` | float | `0.0` | 0 – 24 |
| `beam_y_offset` | float | `0.0` | -30 – 30 |
| `common_shorter_beam` | bool | `true` | — |
| `beam_alpha` | float | `0.75` | 0 – 1 |
| `min_beam_alpha` | float | `0.0` | 0 – 1 |
| `solid_beam` | bool | `true` | — |
| `white_center` | bool | `true` | — |
| `glowing_beam` | bool | `true` | — |
| `render_distance` | float | `24.0` | 0 – 128 |
| `change_distance` | float | `16.0` | 0 – 128 |
| `change_offset` | float | `2.0` | 0 – 128 |
| `beam_opacity_on_approach` | enum | `fade_in` | `disabled` / `fade_out` / `fade_in` |
| `beam_size_on_approach` | enum | `disabled` | `disabled` / `shrink` / `grow` |
| `require_on_ground` | bool | `true` | — |

### `GroundGlow` category

| Key | Type | Default | Range / values |
|-----|------|---------|----------------|
| `glow_effect` | bool | `true` | — |
| `glow_custom_shader` | string | *(none)* | shader name (section 7) |
| `use_glow_gradient` | bool | `false` | — |
| `glow_gradient_modifiers` | list | `["-h50","+s35","-v50"]` | color modifiers |
| `glow_gradient_start` | float | `0.0` | 0 – 100 |
| `glow_gradient_end` | float | `100.0` | 0 – 100 |
| `smooth_glow_effect_radius` | bool | `false` | — |
| `smooth_glow_effect_alpha` | bool | `true` | — |
| `glow_effect_texture` | texture | `glow` | glow texture (section 6.2) |
| `glow_effect_radius` | float | `0.5` | 0.00001 – 3 |
| `glow_effect_alpha` | float | `0.8` | 0 – 1 |
| `pulse_glow` | bool | `true` | — |
| `pulse_glow_speed` | float | `1.0` | 0 – 10 |
| `pulse_glow_min_alpha` | float | `0.8` | 0 – 1 |
| `pulse_glow_max_alpha` | float | `1.0` | 0 – 1 |
| `pulse_glow_min_radius` | float | `0.5` | 0 – 3 |
| `pulse_glow_max_radius` | float | `0.625` | 0 – 3 |
| `rotate_glow` | bool | `false` | — |
| `glow_rotate_clockwise` | bool | `true` | — |
| `glow_rotation_speed` | float | `1.0` | 0 – 50 |

### `Particles` category

| Key | Type | Default | Range / values |
|-----|------|---------|----------------|
| `particles` | bool | `true` | — |
| `particle_texture` | texture | `glow` | particle texture (section 6.1) |
| `particle_color_mode` | enum | `particle_overlay` | `add` / `glow_overlay` / `particle_overlay` |
| `particle_inherits_color` | bool | `true` | — |
| `tick_per_particle_sprite_update` | int | `1` | 0 – 20 |
| `particle_count` | float | `5.0` | 1 – 20 |
| `particle_lifetime` | int | `15` | 1 – 100 |
| `particle_size` | float | `0.25` | 0.00001 – 10 |
| `particle_random_size` | bool | `true` | — |
| `particle_radius` | float | `0.1` | 0.00001 – 10 |
| `particle_y_offset` | float | `0.0` | -35 – 35 |
| `particle_random_y` | bool | `true` | — |
| `particle_speed` | float | `0.2` | 0.00001 – 10 |
| `particle_speed_x` | float | `0.2` | 0 – 10 |
| `particle_speed_y` | float | `0.01` | 0 – 10 |
| `particle_speed_z` | float | `0.2` | 0 – 10 |
| `particle_use_constant_vertical_speed` | bool | `false` | — |
| `randomness_intensity` | float | `0.05` | 0 – 1 |
| `particle_rare_only` | bool | `true` | — |
| `particle_direction_x` | float | `0.0` | 0 – 1 |
| `particle_direction_y` | float | `1.0` | 0 – 1 |
| `particle_direction_z` | float | `0.0` | 0 – 1 |
| `spin_around_beam` | bool | `true` | — |
| `trails` | bool | `true` | — |
| `trail_particles_invisible` | bool | `true` | — |
| `trail_use_scale` | bool | `true` | — |
| `trail_scale_height_equals_beam_height` | bool | `true` | — |
| `trail_scale_height` | float | `3.0` | 0.00001 – 24 |
| `trail_chance` | float | `0.4` | 0 – 1 |
| `trail_width` | float | `0.2` | 0.00001 – 10 |
| `trail_length` | int | `30` | 1 – 200 |
| `trail_frequency` | int | `1` | 1 – 200 |

---

### `Items` category

| Key | Type | Default | Values |
|-----|------|---------|--------|
| `items_glow` | bool | `false` | — |
| `all_items` | bool | `false` | — |
| `only_equipment` | bool | `true` | — |
| `only_rare` | bool | `true` | — |
| `whitelist` | list | `[]` | Item IDs (`modid:item`) or namespaces (`modid`) |
| `blacklist` | list | `[]` | Same as above |
| `color_overrides` | list | `[]` | `name=color` (see below) |

#### `color_overrides`

Each entry has the format `name=color`, where:

- `name` can be an **item ID** (`minecraft:diamond`), a **namespace** (`minecraft`) or a **tag** (`#minecraft:swords`).
- `color` is a hex value (`#RGB`, `#RRGGBB`, `#RRGGBBAA`).

Example: `["minecraft:diamond=#FF0000", "#minecraft:music_discs=#00FF00"]`.

### `Nametags` category

| Key | Type | Default | Range / values |
|-----|------|---------|----------------|
| `advanced_tooltips` | bool | `true` | — |
| `worldspace_tooltips` | bool | `true` | — |
| `item_frame_tooltips` | bool | `true` | — |
| `render_tooltips_in_third_person_view` | bool | `true` | — |
| `borders` | bool | `true` | — |
| `render_nametags` | bool | `true` | — |
| `render_nametags_onlook` | bool | `true` | — |
| `render_item_rarity` | bool | `true` | — |
| `render_item_rarity_in_tooltip` | bool | `true` | — |
| `render_stackcount` | bool | `true` | — |
| `nametag_look_sensitivity` | float | `0.018` | 0 – 5 |
| `nametag_text_alpha` | float | `1.0` | 0 – 1 |
| `nametag_background_alpha` | float | `0.5` | 0 – 1 |
| `nametag_scale` | float | `1.0` | -10 – 10 |
| `nametag_y_offset` | float | `0.75` | -30 – 30 |
| `white_rarities` | bool | `false` | — |
| `vanilla_rarities` | bool | `false` | — |
| `screen_tooltips_require_crouch` | bool | `true` | — |
| `combine_name_and_rarity` | bool | `false` | — |
| `custom_rarities` | list | `[]` | (see below) |
| `always_draw_rarities_on` | list | `["#minecraft:music_discs"]` | IDs/namespaces/tags |

#### `always_draw_rarities_on` / `custom_rarities`

Both use the same "registry list" syntax: **item ID**, **namespace** or **`#tag`** (e.g. `#minecraft:music_discs`). `always_draw_rarities_on` forces the rarity of those items to be drawn.

---

## 11. Color modifiers

Used in `beam_gradient_modifiers` and `glow_gradient_modifiers`. Format: `[+|-|=][channel][amount]`.

| Operator | Meaning |
|----------|---------|
| `+` | adds the amount |
| `-` | subtracts the amount |
| `=` | sets the exact value |

| Channel | Meaning | Range |
|---------|---------|-------|
| `r` | red (RGB) | 0 – 255 |
| `g` | green (RGB) | 0 – 255 |
| `b` | blue (RGB) | 0 – 255 |
| `a` | alpha (RGB) | 0 – 255 |
| `h` | hue (HSV) | 0 – 360 |
| `s` | saturation (HSV) | 0 – 255 |
| `v` | value/brightness (HSV) | 0 – 255 |

Real examples from the mod: `-h50`, `+s35`, `-v50`, `+r64`, `+g64`, `+b64`, `+h20`, `+h30`.

---

## 12. Complete example

A minimal resource pack that makes every diamond glow red with heart particles:

```
my_pack/
├── pack.mcmeta
└── assets/
    └── lootbeams/
        └── custom_rarities.json
```

```json
{
  "custom_rarities": [
    {
      "id": "red_diamond",
      "name": "Red Diamond",
      "color": "#ff0000",
      "config": {
        "particle_texture": "lootbeams:heart",
        "particle_count": 10,
        "particle_size": 1,
        "beam_height": 4
      },
      "selectors": ["minecraft:diamond"]
    }
  ]
}
```

And to use your own glow texture, add it and reference it:

```
my_pack/assets/lootbeams/textures/ground_glow_effects/my_glow.png
```

```json
"config": { "glow_effect_texture": "lootbeams:my_glow" }
```

---

## Notes and limitations (verified in the code)

- The rarities file is **always** read from `lootbeams:custom_rarities.json` (other namespaces are not read).
- **Custom shaders** have a different format between 1.21.1 (`.json`) and 1.21.11+ (only `.vsh`/`.fsh`).
- `animated_color` only has an effect if **Prism** is installed.
- There is no in-game command to write the per-item NBT config.
- Droplight and beam textures are fixed IDs; a resource pack can only override them.
- `particle_texture` and `glow_effect_texture` accept `namespace:name` or just `name` (default namespace `lootbeams`).
