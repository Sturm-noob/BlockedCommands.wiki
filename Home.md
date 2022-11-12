[PlaceholderAPI]: https://github.com/PlaceholderAPI

## Синтаксис конфига:
```
context:
  firstContext: "1 = 1"
  secondContext: "%player_name% = Sturm"
commands:
  "gamemode 1":
    contexts: [firstContext, secondContext]
    message: "Command blocked"
  "gamemode 2":
    contexts: [firstContext]
    message:
      secondContext: "message"
      firstContext: "other message"
      default: "first context is always true"
```

## Заполнители
1) В условии, исполняемой и дополнительных командах и сообщении доступны заполнители по умолчанию:  
```%x% %y% %z% %block-x% %block-y% %block-z% %world% %health% %level% %food% %kills% %deaths% %played-server%```
2) Доступны заполнители из [PlaceholderAPI][PlaceholderAPI]

## Условия
Доступные операторы **<  >  =  >=  <=  !=  ==**  
Доступные логические операции **&&** *(и)*, **||** *(или)*, **!!** *(не)*  
Проверка, является ли аргумент целым числом ```%player_name% = int```  
Проверка, является ли аргумент дробным числом ```%player_name% = double```  
Проверка, является ли аргумент булевым значением (true/false) ```%player_name% = bool```
  
**Пример:**
```(x > 1000) && (z > 1000) && (%world% = world_nether)``` - проверяет, находится ли игрок в аду на координатах больших 1000

**API**  
Получить экземпляр BlockedCommandsAPI - BlockedCommandsAPI.getBlockedCommandsAPI()  
Создать контекст:  
  создайте класс, реализующий интерфейс Context  
  метод onContextRequest должен возвращать true, если команда должна быть заблокирована  
  создайте экземпляр BlockedCommand через BlockedCommand.parseFromString("/mycommand")  
  используйте методы экземпляра BlockedCommandsAPI для регистрации контекста команды и задания сообщения