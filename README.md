<div align="center">

# ✦ VASPER VISUALS ✦
**Next-generation orbit-styled glass HUD, Dynamic Island, 3D cosmetics, custom kill effects & client-side visuals for Minecraft 1.21.4 (Fabric).**

*Developed by **Vasper Product***

**Minecraft 1.21.4 (Fabric) · Java 21 · Release v1.1.0**

</div>

---

## ✨ Overview
**Vasper Visuals** is a high-FPS, aesthetic client-side visual mod powered by a custom OpenGL renderer (SDF rounded corners, frosted glass blur, Inter typography, and custom space-themed menus). Designed for smooth PvP visuals and deep customization while automatically respecting server rules.

- **Open ClickGUI:** `Right Shift` (`LMB` — toggle, `RMB` — settings, `MMB` — bind key, `Del` — clear bind)
- **3D Wardrobe & Shop:** Hat button in the ClickGUI header (interactive 3D model rotation & coin unlock system)
- **In-Game Texture Painter (Custom RP):** `O` or `/vrp [texture]` (saves directly to `resourcepacks/Vasper RP`)
- **Chat HUD Editor:** Open chat to drag HUD elements (`Double-click` held item to move, `RMB` — rotate, `Scroll` — depth, `Shift + Scroll` — scale, `MMB` — reset)

---

## 🚀 Features

### 🖥️ HUD (11 Elements)
- **Dynamic Island:** Priority-based interactive top pill (events, active combat, held item, idle). Triggers on Totem Popped, Golden/Enchanted Apple, module toggles, and server combat messages (`config/vasper_visuals/combat_keywords.txt` — chat, action bar, boss bar).
- **Watermark:** `VASPER` logo, FPS, ping, real-time clock, and player rank badge.
- **Compass & Coordinates:** Horizon tape compass, XYZ, biome display, and automatic Overworld/Nether converter.
- **Hotbar Dock:** Spring-animated glass hotbar dock integrating health, hunger, armor, air, and XP bars.
- **Target HUD:** Player face or mob spawn egg icon, name, HP, and smooth damage trail health bar.
- **Keystrokes, Effects & Armor:** WASD, Space, LMB/RMB, CPS counter, active potion timers, and armor durability + held item.
- **PvP Stats & Combo & Reach:** Movement speed (`b/s`), totem/gapple/crystal counters, hit streak, best combo, and last hit reach.

### 🌌 Visuals (21 Modules)
- **Atmosphere & Custom Sky:** 9 modes (*Night, Always, Aurora, Many/Few stars, Nebula, Meteors, Rainbow aurora, Galaxy*).
- **Custom Fog:** 7 presets (*Clear, Light, Thick, Dense, Theme, Mist, Void*).
- **Kill Effects (12 Modes):** Physics-based animations using the target's actual skin, armor, and items (*Nova, Lightning, Souls, Blast, Beheading, Grave Hands, Shatter, Black Hole, Ascension, Disintegrate, Drone Strike, Random*) + kill sound & *Only my kills* filter.
- **Target ESP (12 Modes):** *Ring, Ghosts, Orbit, Hitbox, Square, Crystals, Helix, Halo Rings, Shockwave, Tornado, Light Pillar, Lock Stars* + *Keep after hit*.
- **Skin Totem:** Dynamically generates a custom Totem of Undying texture matching your current player skin.
- **Glass Hands:** Translucent dual-color theme first-person hands with *Shimmer*.
- **Crosshair:** 10 styles with custom size, thickness, color (*Auto, Theme, White, Rainbow*), center dot, hit-marker, outline, and dynamic gap.
- **Particles & Aura:** *Trails* (*Ribbon, Lines, Sparks*), *China Hat* (*Theme, Rainbow, Wireframe*), *Halo* (*Ring, Stars*), *Jump Circles* (*Wave, Double, Hexagon*), *Fireflies* (*Few, Many, Magic*), *Hit Effect*, and *Block Highlight* (*Fill, Outline*).
- **World & Screen Polish:** *Screen Vignette* (*Low health, Theme frame, Damage flash, All*), *Bokeh Dust*, *Enchant Glint* (*Theme, Rainbow, Plasma, Ice*), *Trajectory*, *Break Animation* (*Fill, Frame*), *Motion Blur* (*Light, Medium, Strong*), and *Item Physics*.

### ⚙️ Utilities (19 Modules)
- **Zoom & Freelook:** Smooth zoom (`V` — `2.5x, 3.5x, 6x, 10x`, *Normal* or *Cinematic*) and 360° freelook (`Left Alt` — *Hold* or *Toggle*).
- **Swing Animation, Swing Speed & Hand Position:** 4 styles (*Smooth, Slash, Poke, Spin*), 3 speeds (*Slow, Fast, Snappy*), and full 3D viewmodel offsets.
- **Fake Player:** Client-side dummy entity for testing Target HUD, Target ESP, and Kill Effects (every 5th hit triggers a kill).
- **World & Sound:** *Full Bright* (*Full, Soft*), *World Tweaks* (client-side time including *Timelapse*), *Weather* (*Clear, Rain, Storm*), *Hit Sound* (9 sounds: *Ding, Chime, Marker, Crit, Anvil, Level, Knockback, Trident, Sweep*), and *UI Clicks*.
- **Combat Helpers & Alerts:** *No Render* (removes hurt cam, fire overlay, totem animation, lava/water fog), *Damage Particles*, *Totem Counter*, *Armor Warning*, *Kill Banner* (*KILL* up to *RAMPAGE*), and *Auto Screenshot* (on kill or totem pop, optional hide HUD).
- **Performance & Aspect Ratio:** One-click *Max FPS* optimizer (automatically restores settings when toggled off) and *Aspect Ratio* presets (`4:3` to `21:9`, `1:1`).

### 🪽 Cosmetics (Client-Side Wardrobe & Coin Shop)
- **Headwear (12 Styles):** *Essential Cap, Angel Halo, Crown, Big Crown, Plant, Maid Hat, Propeller Hat, Wizard Hat, Top Hat, Cowboy Hat, Cat Ears, Viking Helmet*.
- **Wings (10 Styles):** Animated 3D voxel wings with custom particles (*Angel, Archangel, Demon, Neon, Phoenix, Void, Aurora, Sakura, Storm, Raven*).
- **Pets (7 Companions):** *Fox, Slime, Ghost, Fairy, Cat, Bunny, Robot*.
- **Mace Weapon Skins (12 3D Models):** *Gold, Wing Axe, Thor Hammer, Death Scythe, Frost Crystal, Blood Mace, Void Star, Emerald Maul, Sakura Bloom, Solar Flare, Magma Crusher, Neon Pulse*.
- **Capes:** *Space, Neon, Animated*.

### 🔄 Swap, Themes, Configs & Accounts
- **Swap (7 Modules):** *Auto Swap (cycle)* + individual off-hand swaps (*Shield, Totem, Gapple, Ench. Gapple, Ball HW, Sphere FT*) with configurable cooldowns (`0.5s – 3.0s`), random jitter, and input buffering.
- **17 Themes & Custom Menus:** *Violet, Rose, Ice, Aurora, Sunset, Ocean, Lava, Mint, Gold, Candy, Cyber, Forest, Blood, Mono, Sakura, Custom, Rainbow* + transparency, glow, *Glass GUI*, *Menu Blur*, and space-themed main/server/world/pause screens.
- **Configs:** Local named profiles (`config/vasper_visuals/configs`) + instant clipboard sharing (`VASPER1:...` and JSON import).
- **Ranks & Coin Economy:** Link your installation via the official Telegram bot to unlock ranks (`User, Media, Admin, Owner`), claim daily coin streaks, and unlock cosmetics in the 3D Wardrobe.
- **Automatic Server Rules:** Automatically disables *Swap, Trajectory,* and *Target ESP* on **HolyWorld**, **SpookyTime**, and **ReallyWorld** while preserving your saved settings.

---

## 📦 Installation
1. Install **Fabric Loader** for **Minecraft 1.21.4** (requires **Java 21**).
2. Place **Fabric API** (1.21.4) into your `.minecraft/mods` folder.
3. Download **`vasper-visuals-1.1.0.jar`** and drop it into `.minecraft/mods`.
4. Launch the game and press **`Right Shift`** to open ClickGUI!

---

<div align="center">
<sub>© 2026 Vasper Product. All Rights Reserved.</sub>
</div>
