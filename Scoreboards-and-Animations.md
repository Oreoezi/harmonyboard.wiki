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