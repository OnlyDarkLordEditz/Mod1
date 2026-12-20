# Powered Swords by Dark Lord Editz (Fabric, Minecraft 26.3)

Four powered weapons, ready to use, plus an easy way to add your own.

| Item | Powers |
|------|--------|
| Frostbite Blade | Freeze + slow, Sharpness VIII |
| Thunder Frost Sword | Lightning, Sharpness VIII |
| Venom Trident | Poison + Wither |
| Void Reaper | Lifesteal + Wither II, Sharpness VIII |

Needs: Minecraft 26.3, Fabric Loader 0.19.5+, Fabric API, Java 25.

## Install
Put the jar and Fabric API in `mods`. Start the game. That's it, the items are in the Combat / Tools
creative tabs, or use `/give @s customitems:frost_sword`.

The first launch creates `config/customitems/` with the 4 built-in item files, which you can edit.

## Add your own items
1. Put `my_item.json` and `my_item.png` in `config/customitems/`
2. Start the game once, then enable the resource pack **POWERED SWORDS BY DARK LORD EDITZ**
   (Options > Resource Packs). It is generated in `resourcepacks/customitems_pack`.
3. Restart the game if the texture does not show yet.

On multiplayer, server and clients need the same item files.

## JSON fields
id, name, description, type (sword|trident|pickaxe|axe|shovel|hoe), texture, model (auto|flat|extruded),
rarity, damage, attack_speed, mining_speed, durability, enchantability, enchantments {"sharpness":8},
powers [lightning, fire, freeze, lifesteal, poison, wither, blind],
effects [{"effect":"minecraft:wither","seconds":5,"level":2}]

`model: auto` (default) uses a flat model for big textures (wider than 32px) so detailed art stays sharp,
and the normal 3D pixel look for 16x16 / 32x32 textures.

## Build
- PC: JDK 25 + Gradle 9.6, run `gradle build`. Jar = build/libs/powered-swords-1.1.0.jar
- Phone / no setup: push this project to GitHub. The Actions tab builds the jar (Artifacts).
