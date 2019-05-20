# Регистрация пользователя

##  Параметры
* username - имя пользователя
* email - почта
* password - md5 хеш пароля
* firstname - имя
* lastname - фамилия

## Пользователь существует
```json
{
    "error": {
        "code": 2002,
        "message": "User already exists"
    },
    "jsonrpc": "2.0"
}
```