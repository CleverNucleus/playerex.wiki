# Using an Attribute with the API
Following on from the previous page, [Adding an Attribute with the API](https://github.com/CleverNucleus/PlayerEx/wiki/Adding-an-Attribute-with-the-API), we will now use Max Mana to do some things in game. Before proceeding, there are some important things to note: 
 - Our attribute's value is synced to the client every time it changes.
 - Our static access point to our attribute ``MAX_MANA`` is lazily loaded and is null on the client until the player has joined a world, and is null on the server until the datapack containing the jsons is loaded (obviously).