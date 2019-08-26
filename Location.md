# Location
### Properties:
* `__weather = {}` - текущая погода
* `__weatherChances = {}` - словарь вероятностей смены погоды

### Base methods:
* `__init__(self, startDescr, description, weather, weatherChances)` - инициализация
* `__repr__(self)` - информация об объекте
* `__str__(self)` - вывод текущего описания
* `__call__(self)` - совершение хода локацией

### Methods:
* `getHi(self)`

### Private methods:
* `__changeWeather(self, message)`
