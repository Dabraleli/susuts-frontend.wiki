# Проверка Email на занятость

##  Параметры
* email - почта, которую нужно проверить на занятость

##  Пример запроса 
```json
{
  "jsonrpc":"2.0",
  "method":"user.checkEmail",
  "params": {
  	"email":"test"
  }
}
```
##  Варианты ответа
### Почта занята
```json
{
    "error": {
        "code": 2002,
        "message": "'test' already exists"
    },
    "jsonrpc": "2.0"
}
```
### Почта свободна
```json
{
    "jsonrpc": "2.0",
    "result": "ok"
}
```