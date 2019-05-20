# Авторизация пользователя

##  Параметры
* username - имя пользователя
* password - md5 хеш пароля

##  Пример запроса 
```json
{
  "jsonrpc":"2.0",
  "method":"user.authorize",
  "params": {
  	"username":"test",
  	"password": "1"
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