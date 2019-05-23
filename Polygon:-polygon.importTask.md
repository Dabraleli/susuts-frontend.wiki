🔒 Необходим уровень (2)  [![Преподаватель](https://img.shields.io/badge/Преподаватель-CCCC00.svg)](https://shields.io/)

# Скачивание задачи

**Внимание!** в данный момент тесты не импортируются, в том числе из условия

##  Параметры
* tid - id задачи на Polygon
* tags - [] массив тегов

##  Пример запроса 
```json
{
	"jsonrpc":"2.0",
	"method":"polygon.importTask",
	"params":{
		"access_token":"eyJhbGciOiJIUzUxMiIsInR5cCI6IkpXVCJ9.eyJhbCI6IjEwIiwiaWQiOiIyIiwidW4iOiJ0ZXN0MSJ9.E6Z1OwRAuf1T+1ttVBiQVdnC5GuyvEXkpqCg29WOkg4RVxKIM1x5QbQlQs8B82L35t3+zKWX5L5g0Wy5qu6AhQ==",
		"tid":54845,
		"tags":["123"]
	}
}
```
##  Варианты ответа
### Успешно
```json
{
    "jsonrpc": "2.0",
    "result": {
        "result": {
            "inputFile": "stdin",
            "interactive": false,
            "memoryLimit": 256,
            "outputFile": "stdout",
            "timeLimit": 1000
        },
        "status": "OK"
    }
}
```