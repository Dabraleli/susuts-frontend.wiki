🔒 Необходим уровень (2)  [![Преподаватель](https://img.shields.io/badge/Преподаватель-CCCC00.svg)](https://shields.io/)

# Получить ключи от Polygon

**Внимание!** Эти ключи сначала нужно задать с помощью [polygon.setCredentials](./../Polygon:-polygon.setCredentials)

##  Пример запроса 
```json
{
	"jsonrpc":"2.0",
	"method":"polygon.getCredentials",
	"params":{
		"access_token":"eyJhbGciOiJIUzUxMiIsInR5cCI6IkpXVCJ9.eyJhbCI6IjEiLCJpZCI6IjIiLCJ1biI6InRlc3QxIn0=.UvESFn+8YNtoxkVtyP5bvQFfiauMqdmD5fIR\/Ol\/PR\/GbNH4v5fVk7bQqMrGE\/G24WLdNutSAIPw8Uy4CSz0XQ=="
	}
}
```
##  Варианты ответа
### Успешно
```json
{
    "jsonrpc": "2.0",
    "result": {
        "key": "fe59f68c178887bac841ec4c7d48e853d3f044b6",
        "secret": "04daa1e5d7bdd8078804db043635fbc6b27d3405"
    }
}
```
### Ключи не заданы, нужно вызвать polygon.setCredentials
```json
{
    "error": {
        "code": 2007,
        "text": "No polygon keys found"
    },
    "jsonrpc": "2.0"
}
```