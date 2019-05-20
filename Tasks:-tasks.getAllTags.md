# Получение списка тегов

##  Пример запроса 
```json
{
	"jsonrpc":"2.0",
	"method":"tasks.getAllTags",
	"params":{}
}
```
##  Варианты ответа
### Успешно
```json
{
    "jsonrpc": "2.0",
    "result": [
        {
            "id": 1,
            "text": "ttt"
        },
        {
            "id": 2,
            "text": "tttr"
        }
    ]
}
```
