# Scoreboard
A scoreboard consists of its title and lines and conditions. 
Currently the only conditions that can be applied are the worlds and permissions in which a scoreboard can be active.

Example:
```
title: "Awesome Scoreboard"
lines:
 - "a%default%a"
 - "Hello donator &c%player%&f,"
 - " "
 - "Online Players: %online%"
 - "  "
 - "&byourserver.gg"
 - "a%default%a"
conditions:
 worlds:
  - world_nether
  - world_the_end
 permission: "donator.perm"
```

# Animation

An animation is composed of its frames and the delay in ticks between them. One tick is equal to a 20th of a second under normal circumstances.

```
delay: 5
lines:
 - "&a========================="
 - "&b========================="
 - "&c========================="
```

# Placeholders

Placeholders are separated by `%`. The plugin has support for [PAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) and [Oraxen](https://www.spigotmc.org/resources/%E2%80%8D%E2%9C%85-25-%E2%98%84%EF%B8%8F-oraxen-add-items-blocks-armors-hats-food-furnitures-plants-and-gui.72448/) but there are built-in placeholders.

### PAPI placeholders
PAPI placeholders are handled by having their name between percentage signs like so ``%placeholder_name%``.

### Oraxen Glyphs
Oraxen glyphs are handled just like in your regular configs like so ``<glyph:name>``.

<details>
  <summary>Built-in Placeholders</summary>

```

%health% - Shows the player health.
%heath_hearts% - Shows the player health in hearts.
%online% - Number of players connected to the server.
%ping% - Player latency to the server in ms.
%player% - Name of the player.
%posx% - X coordinate with one decimal.
%posy% - Y coordinate with one decimal.
%posz% - Z coordinate with one decimal.
%posxow% - X coordinate equivalent in the overworld (in nether * 8, otherwise just their x coordinate)
%poszow% - Z coordinate equivalent in the overworld (in nether * 8, otherwise just their z coordinate)

```
</details>
