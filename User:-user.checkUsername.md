# Проверка имени пользователя на занятость

##  Параметры
* username - имя пользователя, которое нужно проверить на занятость

##  Пример запроса 
```json
{
  "jsonrpc":"2.0",
  "method":"user.checkUsername",
  "params": {
  	"username":"test"
  }
}
```
##  Варианты ответа
### Имя пользователя занято
```json
{
    "error": {
        "code": 2002,
        "message": "'test' already exists"
    },
    "jsonrpc": "2.0"
}
```
### Имя пользователя свободно
```json
{
    "jsonrpc": "2.0",
    "result": "ok"
}
```