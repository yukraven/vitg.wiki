# Location
### Properties:
* `__startDescr = "" ` - стартовое описание
* `__description = ""` - текущее описание (меняется в зависимости от погоды)
* `__weather = 1` - текущая погода
* `__weatherChances = []` - массив вероятностей смены погоды
* `__expectedCommands = []` - массив ожидаемых команд

### Base methods:
* `__init__(self, startDescr, description, weather, weatherChances)` - инициализация
* `__repr__()` - информация об объекте
* `__str__()` - вывод текущего описания
* `__call__()` - совершение хода локацией

### Methods:
* `getHi()` - вывод стартового описания