# Авторизация пользователя

##  Параметры
* username - имя пользователя
* password - md5 хеш пароля
* access_level - уровень доступа

## Уровни доступа
* 1 - обычный пользователь (студент)
* 2 - преподаватель
* 3 - модератор
* 4 - администратор
* 10 - глобальный администратор с правами запуска/перезапуска и глубокой переконфигурации всей системы

##  Пример запроса 
```json
{
  "jsonrpc":"2.0",
  "method":"user.authorize",
  "params": {
  	"username":"test",
  	"password": "1",
  	"access_level": 10
  }
}
```
##  Варианты ответа
### Пользователь успешно авторизован
```json
{
    "jsonrpc": "2.0",
    "result": "eyJhbGciOiJIUzUxMiIsInR5cCI6IkpXVCJ9.eyJhbCI6IjAiLCJpZCI6IjEiLCJ1biI6InRlc3QifQ==.2NEJ14hohRIL2SL6RuLRqK2HAANcnWeU93paI4cOImkoiX6jsJjn+mDuXbKREXOLWI35nR+HO59hYHzQhxemTg=="
}
```
### Если уровень доступа пользователя меньше, чем запрошенный
```json
{
    "error": {
        "code": 2003,
        "message": "User has lower access_level than requested"
    },
    "jsonrpc": "2.0"
}
```
### Неверный пароль
```json
{
    "error": {
        "code": 2004,
        "message": "Wrong password"
    },
    "jsonrpc": "2.0"
}
```
### Пользователь не существует
```json
{
    "error": {
        "code": 2005,
        "message": "No such user"
    },
    "jsonrpc": "2.0"
}
```