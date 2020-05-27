# Welcome to the EduardAPI wiki!
### Here you will learn how to use the API called with my name.
_This API is only for players who wants to make plugins faster but is not recommended if you want to have a deep learning of Bukkit API_

When you need to make a **Scoreboard**, you don't need to create all the code from scratch, I had created a class **DisplayBoard** that make a Scoreboard faster

**FakePlayer** class is used on DisplayBoard class

_Creating fake offline player_

`FakePlayer fake = new FakePlayer("PlayerName");`

_Getting offline UUID_

`UUID playerId = fake.getUUID()`


Making a Scoreboard using this class FakePlayer reduce a lot of Lag because `Bukkit.getOfflinePlayer("NickName")` have a loop through **All offline players** that have entered in the server

Look this page to see all [DisplayBoard Tutorial](https://github.com/EduardMaster/Curso-de-Plugins/blob/master/src/net/eduard/curso/scoreboard/ScoreboardComDisplayboard.java)

If you want to test that class use this on onEnable() method

`ScoreboardComDisplayboard.ligar(this);`


**Using DisplayBoard class from scratch**

Setting a header to a Scoreboard

`displayBoard.setDisplay("&6Skywars");`

Creating an empty line

`displayBoard.empty(15)`

Creating a custom line

`displayBoard.set(15,"&bPlayerName: $playerName")`

Applying a scoreboard to a Player

`displayBoard.apply(player)`

