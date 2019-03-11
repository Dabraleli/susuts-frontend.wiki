# Получение информации о пользователе

##  Параметры
* uid - идентификатор пользователя

##  Пример запроса 
```json
{
  "jsonrpc":"2.0",
  "method":"user.getInfo",
  "params":{
  	"uid": 1
  }
}
```
##  Варианты ответа
### Пользователь существует
```json
{
    "jsonrpc": "2.0",
    "result": {
        "access_level": 10,
        "email": "test",
        "firstname": "test",
        "lastname": "test",
        "username": "test"
    }
}
```
### Пользователь не существует
```json
{
    "error": {
        "code": 2001,
        "message": "not_found"
    },
    "jsonrpc": "2.0"
}
```