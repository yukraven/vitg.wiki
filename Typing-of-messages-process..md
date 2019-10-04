1. [Player](https://github.com/yukraven/vitg/wiki/Player.) tapes the [message](). 
2. [MessageGetter]() sends it to [Parser]().
3. [Parser]() gets list of [commands]() and [keys]() from [message]().
4. [Parser]() gets list of [actions]() - dictionaries with [commands]() and corresponding [keys]().
5. [Parser]() sends [actions]() to [HeroController]().
6. [HeroController]() validates list of [actions](), prepare the [move]() and call the playerMadeMove method of [Scene]().