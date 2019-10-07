1. [Player](https://github.com/yukraven/vitg/wiki/Player) tapes the [message](https://github.com/yukraven/vitg/wiki/Message). 
2. [GameMaster](https://github.com/yukraven/vitg/wiki/GameMaster) checks the dictionary of [current heroes](https://github.com/yukraven/vitg/wiki/CurrentHeroes), checks "players" table of [database](https://github.com/yukraven/vitg/wiki/Database) if not found it in [currents](https://github.com/yukraven/vitg/wiki/CurrentHeroes) and create another current one. 
3. [GameMaster](https://github.com/yukraven/vitg/wiki/GameMaster) send message to [Parser](https://github.com/yukraven/vitg/wiki/Parser).
4. [Parser](https://github.com/yukraven/vitg/wiki/Parser) gets list of [commands](https://github.com/yukraven/vitg/wiki/Commands) and [keys](https://github.com/yukraven/vitg/wiki/Keys) from [message](https://github.com/yukraven/vitg/wiki/Message).
5. [Parser](https://github.com/yukraven/vitg/wiki/Parser) gets list of [actionsNL]() - dictionaries with [commandsNL]() and corresponding [keysNL]().
6. [ParserNL]() returns [actionsNL]() to [GameMasterNL]().
7. [GameMasterNL]() sends [actionsNL]() and [current heroNL]() to [HeroControllerNL].
8. [HeroControllerNL]() validates list of [actionsNL](), prepare the [moveNL]() and call the playerMadeMove method of [SceneNL]().