# **Events**:
 - [PlayerRankChangeEvent](https://github.com/maxjackson2/Minecraftranks/blob/main/src/main/java/com/minecraft/ranks/api/events/PlayerRankChangeEvent.java)([OfflinePlayer](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/OfflinePlayer.html), Rank) - Called when the rank of the player changes

# Main Classes
**[Rank](https://github.com/maxjackson2/Minecraftranks/blob/main/src/main/java/com/minecraft/ranks/api/ranks/Rank.java) class**:
  - Field: suffix (String)
  - Field: displayName (String)
  - Field: Permissions (List<String>)
  - Method: [getSuffix](https://github.com/maxjackson2/Minecraftranks/blob/main/src/main/java/com/minecraft/ranks/api/ranks/Rank.java#L19)() - Returns the suffix of the rank
  - Method: [getDisplayName](https://github.com/maxjackson2/Minecraftranks/blob/main/src/main/java/com/minecraft/ranks/api/ranks/Rank.java#L23)() - Returns the displayName of the rank
  - Interface Method: [getPrefix](https://github.com/maxjackson2/Minecraftranks/blob/58e5bd4252fc7ee02fa7d9a09a35a4dab98be0b5/src/main/java/com/minecraft/ranks/api/ranks/IRank.java#L5)() - Returns the prefix set by the player
  - Interface Method: [getName](https://github.com/maxjackson2/Minecraftranks/blob/58e5bd4252fc7ee02fa7d9a09a35a4dab98be0b5/src/main/java/com/minecraft/ranks/api/ranks/IRank.java#L6)() - Returns the name of rank set by the player
  - Method: [setDisplayName](https://github.com/maxjackson2/Minecraftranks/blob/main/src/main/java/com/minecraft/ranks/api/ranks/Rank.java#L27)(String) - Set's  a display name
  - Method: [setSuffix](https://github.com/maxjackson2/Minecraftranks/blob/main/src/main/java/com/minecraft/ranks/api/ranks/Rank.java#L31)(String) - Set's a suffix
  - Method: [setPermissions](https://github.com/maxjackson2/Minecraftranks/blob/main/src/main/java/com/minecraft/ranks/api/ranks/Rank.java#L35)(List<String>) - Updates the Permissions list
  - Method: [getPermissions](https://github.com/maxjackson2/Minecraftranks/blob/main/src/main/java/com/minecraft/ranks/api/ranks/Rank.java#L39)() - Returns the permissions list
  - Method: [addPermission](https://github.com/maxjackson2/Minecraftranks/blob/main/src/main/java/com/minecraft/ranks/api/ranks/Rank.java#L43)(String) - Adds a permission and returns boolean if the permission was added
  - Method: [addPermission](https://github.com/maxjackson2/Minecraftranks/blob/main/src/main/java/com/minecraft/ranks/api/ranks/Rank.java#L52)([Permission](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/permissions/Permission.html)) - Adds a permission and returns boolean if the permission was added
  - Method: [save](https://github.com/maxjackson2/Minecraftranks/blob/main/src/main/java/com/minecraft/ranks/api/ranks/Rank.java#L61)() - Used to save the rank into ranks.yml file returns true of the file is saved

**[MinecraftRanksAPI](https://github.com/maxjackson2/Minecraftranks/blob/main/src/main/java/com/minecraft/ranks/api/MinecraftRanksAPI.java) class**:
  - Method: [getPlugin](https://github.com/maxjackson2/Minecraftranks/blob/main/src/main/java/com/minecraft/ranks/api/MinecraftRanksAPI.java#L19)() - Returns the plugin
  - Method: [isRankCreated](https://github.com/maxjackson2/Minecraftranks/blob/main/src/main/java/com/minecraft/ranks/api/MinecraftRanksAPI.java#L23)([Rank](https://github.com/maxjackson2/Minecraftranks/blob/main/src/main/java/com/minecraft/ranks/api/ranks/Rank.java)) - Returns boolean if rank is created and saved in ranks.yml
  - Method: [isRankCreated](https://github.com/maxjackson2/Minecraftranks/blob/main/src/main/java/com/minecraft/ranks/api/MinecraftRanksAPI.java#L29)(String) - Returns boolean if rank is created and saved in ranks.yml
  - Method: [saveRank](https://github.com/maxjackson2/Minecraftranks/blob/main/src/main/java/com/minecraft/ranks/api/MinecraftRanksAPI.java#L35)([Rank](https://github.com/maxjackson2/Minecraftranks/blob/main/src/main/java/com/minecraft/ranks/api/ranks/Rank.java)) - Saves the rank into the ranks.yml file, Returns boolean
  - Method: [rankPlayer](https://github.com/maxjackson2/Minecraftranks/blob/main/src/main/java/com/minecraft/ranks/api/MinecraftRanksAPI.java#L39)([OfflinePlayer](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/OfflinePlayer.html), Rank) - Ranks a offline player
  - Method: [rankPlayer](https://github.com/maxjackson2/Minecraftranks/blob/main/src/main/java/com/minecraft/ranks/api/MinecraftRanksAPI.java#L68)([OfflinePlayer](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/OfflinePlayer.html), String) - Ranks a offline player
  - Method: [getRankFromConfig](https://github.com/maxjackson2/Minecraftranks/blob/main/src/main/java/com/minecraft/ranks/api/MinecraftRanksAPI.java#L101)(String) - Returns the rank saved in the config