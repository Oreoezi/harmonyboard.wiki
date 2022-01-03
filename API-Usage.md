# General Usage

In order to use the HarmonyBoard API you must add it as a dependency.

pom.xml
```
<dependency>
  <groupId>me.oreoezi.harmonyboard</groupId>
  <artifactId>harmonyboard</artifactId>
  <version>version</version>
</dependency> 
```
config.yml
```
softdepend: [HarmonyBoard]
```

# Placeholders

## Registering a placeholder

Registering placeholders is done using the placeholder list. Here is an example of a placeholder that shows a player's experience.
```
        HarmonyBoardAPI hboard = new HarmonyBoardAPI();
        hboard.getPlaceholderList().registerPlaceholder(new HarmonyPlaceholder() {
            @Override
            public String getName() {
                return "exp";
            }
            @Override
            public String getValue(HarmonyPlayer player) {
                return String.valueOf(player.getPlayer().getExp());
            }
        });
```
Now using the placeholder `%exp%` in any scoreboard will display it.

## Unregistering a placeholder

That can be done by giving it the placeholder instance or name. 

```
hboard.getPlaceholderList().unregisterPlaceholder("exp");
```

# Player list

Getting a player can be either done using an index, their username or their bukkit player instance.

```
HarmonyPlayer hplayer = hboard.getPlayerList().getPlayer(event.getPlayer());
```

That will return a HarmonyPlayer or null if the player is offline / has their scoreboard toggled off.

In order to remove a player's scoreboard and remove them from the list you can use the `HarmonyPlayer#destroy` method. <br>
The `PlayerList#removePlayer` method is only designed to be run in the thread and might cause errors as a result of using it.

## Changing a player's scoreboard

It is advised that you remove their scoreboard and initialize a new one by creating a new HarmonyPlayer instance using the constructor ```HarmonyPlayer(Player)```.

```
        HarmonyPlayer hplayer = hboard.getPlayerList().getPlayer(event.getPlayer());
        if (hplayer != null) hplayer.destroy();
        HarmonyPlayer newplayer = new HarmonyPlayer(event.getPlayer());
```

Now it's time to set their scoreboard, create it and add them to the player list.
Each player's scoreboard consists of a string array, each element representing a line on the scoreboard.
<br>Methods:<br>
`HarmonyPlayer#setPreset(String[] preset)` only sets the lines.<br>
`HarmonyPlayer#setPreset(String title, String[] preset)` sets the lines and title in one method.<br>
`HarmonyPlayer#setTitle(String title)` sets the title.<br>

Example:
```
        String[] preset = {"This is a custom preset", "Cool, isn't it?"};
        newplayer.setPreset("Cool title", preset);
        newplayer.getScoreboard().create();
        hboard.getPlayerList().addPlayer(newplayer);
```

It is important that the scoreboard gets created before the player gets added into the list.

# Scoreboard Templates

Scoreboard templates store the lines, title and conditions required to display the scoreboard.

## Getting a template

You can get a scoreboard template by the name of the scoreboard.
```
ScoreboardTemplate default = hboard.getScoreboardTemplate("default");
```
<br>Methods:<br>
`ScoreboardTemplate#getName` returns the name.<br>
`ScoreboardTemplate#getPreset` returns the preset.<br>
`ScoreboardTemplate#getTitle` returns the title.<br>
`ScoreboardTemplate#isMatching(Player)` takes a player as argument and returns whether they are eligible for the scoreboard. <br>




