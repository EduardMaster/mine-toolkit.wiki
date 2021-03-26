# Welcome to the EduardAPI wiki!
### Here you will learn how to use my API.
This API is for my use purpose but, if you intereset in knowing see down below the principals uses of it.

When you need to make a **Scoreboard**, you don't need to create all the code from scratch, I had created a class **DisplayBoard** that make a Scoreboard faster

**FakePlayer** class is used on DisplayBoard class

_Creating fake offline player_

`FakePlayer fake = new FakePlayer("PlayerName");`

_Getting offline UUID_

`UUID playerId = fake.getUUID()`


Creating a Scoreboard using this class FakePlayer is better than use `Bukkit.getOfflinePlayer("NickName")` because not register offline player in the server.

Look this page to see whole [DisplayBoard Tutorial](https://github.com/EduardMaster/Curso-de-Plugins/blob/master/src/main/java/net/eduard/curso/dependencia/ScoreboardComDisplayboard.java)

**Using DisplayBoard class from scratch**

Setting a header to a Scoreboard

`displayBoard.setDisplay("&6Skywars");`

Creating an empty line

`displayBoard.empty(15)`

Creating a custom line

`displayBoard.set(15,"&bPlayerName: $playerName")`

Applying a scoreboard to a Player

`displayBoard.apply(player)`

Coming soon more Tutorials

