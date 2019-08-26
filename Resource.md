# Resource
### Properties:
* `__startDescription = "" ` - стартовое описание
* `__description = ""` - текущее описание (меняется в зависимости от состояния)
* `__expectedCommands = []` - массив ожидаемых команд

### Base methods:
* `__init__(self, startDescription, description, expectedCommands)` - инициализация
* `__repr__()` - информация об объекте
* `__str__()` - вывод текущего описания

### Methods:
* `getHi()` - вывод стартового описания