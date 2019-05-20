# Регистрация пользователя

##  Параметры
* username - имя пользователя
* email - почта
* password - md5 хеш пароля
* firstname - имя
* lastname - фамилия

## Пример запроса
```json
{
	"jsonrpc":"2.0",
	"method":"user.register",
	"params":{
		"username":"test1",
		"email":"test1",
		"password":"test1",
		"firstname":"test1",
		"lastname":"test1"
	}
}
```

## Варианты ответа
### Успешно
```json
{
    "jsonrpc": "2.0",
    "result": "test12"
}
```

### Пользователь существует
```json
{
    "error": {
        "code": 2002,
        "message": "User already exists"
    },
    "jsonrpc": "2.0"
}
```