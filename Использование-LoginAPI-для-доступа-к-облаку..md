# Авторизация и получение токена.
Для получения авторизационного токена необходимо отправить `POST`-запрос по адресу: api/authtoken/

Параметры:
* username
* password
### Пример использования на языке python:
```
params = {
    "username": "Your_username",
    "password": "Your_pa$$word"
}
print(requests.post('http://127.0.0.1:8000/api/authtoken/', params).json())
```
При правильном запросе вам вернется токен в виде JSON с ключом token.
При неправильно вернется JSON с ключом FAILED.