# Получение задачи

##  Параметры
* tid - идентификатор задачи

##  Пример запроса 
```json
{
	"jsonrpc":"2.0",
	"method":"task.get",
	"params":{
		"access_token":"eyJhbGciOiJIUzUxMiIsInR5cCI6IkpXVCJ9.eyJhbCI6IjEwIiwiaWQiOiIyIiwidW4iOiJkYWJyYWxlbGkifQ==.7kVp+\/FwuIlmrLUTzawRmkHA0xbOMqXh2FL9QNJflh+WPCtNclt82mTYVBqvIVI7o6GkN9QuXq47abuEip4w7Q==",
		"tid":1
	}
}
```
##  Варианты ответа
### Успех
```json
{
    "jsonrpc": "2.0",
    "result": {
        "example": "",
        "input": "Вводятся 3 числа: $n$, $m$ и $k$; $k$ не равно $n \\times m$. Гарантируется, что количество долек в шоколадке не превосходит $10^18$. ",
        "legend": "Маша решила поделиться с другом шоколадкой. При этом она хочет отломить ровно $k$ долек. Шоколадка имеет размеры $n \\times m$ долек, а чтобы не испортить маникюр можно сделать один разлом по прямой между дольками (то есть разломить шоколадку на два прямоугольника).",
        "memory_limit": 64,
        "name": "",
        "notes": "",
        "output": "Выведите слово YES, если возможно отломить указанное число долек, в противном случае выведите слово NO.",
        "time_limit": 500,
        "tutorial": ""
    }
}
```
### Задача не существует
```json
{
    "error": {
        "code": 2001,
        "text": "Task with id=2 don't exists"
    },
    "jsonrpc": "2.0"
}
```