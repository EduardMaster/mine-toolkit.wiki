Welcome to the EduardAPI wiki!
Here you will learn how to use the API called with my name. This API is only for players who wants to make plugins faster but is not recommended if you want to have a deep learning of Bukkit API

_Creating fake offline player_

`FakePlayer fake = new FakePlayer("PlayerName");`

_Getting offline UUID_

`UUID playerId = fake.getUUID()`


Doing Scoreboard using this class FakePlayer reduce a lot of Lag because Bukkit.getOfflinePlayer("NickName") have a loop of the All offline players that have entered in the server




