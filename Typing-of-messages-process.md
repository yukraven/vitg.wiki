1. [Player](https://github.com/yukraven/vitg/wiki/Player.) tapes the [messageNL](). 
2. [GameMasterNL]() checks the dictionary of [current heroesNL](), checks "players" table of [databaseNL]() if not found it in [currentsNL]() and create another current one. 
3. [GameMasterNL]() send message to [ParserNL]().
4. [ParserNL]() gets list of [commandsNL]() and [keysNL]() from [messageNL]().
5. [ParserNL]() gets list of [actionsNL]() - dictionaries with [commandsNL]() and corresponding [keysNL]().
6. [ParserNL]() returns [actionsNL]() to [GameMasterNL]().
7. [GameMasterNL]() sends [actionsNL]() and [current heroNL]() to [HeroControllerNL].
8. [HeroControllerNL]() validates list of [actionsNL](), prepare the [moveNL]() and call the playerMadeMove method of [SceneNL]().