🔒 Необходим уровень (2)  [![Преподаватель](https://img.shields.io/badge/Преподаватель-CCCC00.svg)](https://shields.io/)

# Получить список доступных задач из Polygon

##  Пример запроса 
```json
{
	"jsonrpc":"2.0",
	"method":"polygon.getTasksList",
	"params":{
		"access_token":"eyJhbGciOiJIUzUxMiIsInR5cCI6IkpXVCJ9.eyJhbCI6IjEwIiwiaWQiOiIyIiwidW4iOiJ0ZXN0MSJ9.E6Z1OwRAuf1T+1ttVBiQVdnC5GuyvEXkpqCg29WOkg4RVxKIM1x5QbQlQs8B82L35t3+zKWX5L5g0Wy5qu6AhQ=="
	}
}
```
##  Варианты ответа
### Успешно
```json
{
    "jsonrpc": "2.0",
    "result": [
        {
            "id": 54840,
            "name": "salad"
        },
        {
            "id": 54852,
            "name": "string-distance"
        },
        {
            "id": 54845,
            "name": "contest-log"
        }
    ]
}
```