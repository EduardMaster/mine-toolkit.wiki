# Welcome to the EduardAPI wiki!
### Here you will learn how to use my API.

Class **game.FakePlayer** is a way to create _OfflinePlayer_ but not register in the Server

When you need to make a **Scoreboard** in a server before 1.8, you can only do it using OfflinePlayer, for that reason I created **FakePlayer** that priorizes the **hashCode()** to the PlayerName not UUID like **OfflinePlayer** class does.

**FakePlayer** modify the **hashCode()** to the be based on PlayerName not on UUID like **OfflinePlayer** class does.
OBS:_hashcode() is a method that inform the HashMap what it the Integer of this Key

I use **FakePlayer** to make plugins using `HashMap<FakePlayer Double>` to save Players Money and others informations (for small plugins), big plugins I create new Object that inside has a variable `FakePlayer player;`

_Creating fake offline player_
`FakePlayer fake = new FakePlayer("PlayerName");`

Complete tutorial Here (Portuguese): [DisplayBoard Tutorial](https://github.com/EduardMaster/Curso-de-Plugins/blob/master/src/main/java/net/eduard/curso/dependencia/ScoreboardComDisplayboard.java)

Setting a header to a Scoreboard

`displayBoard.setDisplay("&6Skywars");`

Creating an empty line

`displayBoard.empty(15)`

Creating a custom line

`displayBoard.set(15,"&bPlayerName: $playerName")`

Applying a scoreboard to a Player

`displayBoard.apply(player)`

# Coming soon more Tutorials

