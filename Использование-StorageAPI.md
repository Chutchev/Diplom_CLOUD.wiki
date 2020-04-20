# Получение всех файлов пользователя
Для получения всех файлов пользователя необходимо отправить `GET`-запрос по адресу: /api/files/. В headers записать строку: Authorization Token [{your_token}](https://github.com/Chutchev/Diplom_CLOUD/wiki/%D0%98%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-LoginAPI-%D0%B4%D0%BB%D1%8F-%D0%B4%D0%BE%D1%81%D1%82%D1%83%D0%BF%D0%B0-%D0%BA-%D0%BE%D0%B1%D0%BB%D0%B0%D0%BA%D1%83.). Параметры передавать не нужно.  
Пример использования:
```
headers = {
    "Authorization": "Token {TOKEN}"
}

print(requests.get('http://127.0.0.1:8000/api/files/', headers=headers).json())
```
# Удаление файла
Для получения всех файлов пользователя необходимо отправить `DELETE`-запрос по адресу: /api/files/upload. В headers записать строку: Authorization Token [{your_token}](https://github.com/Chutchev/Diplom_CLOUD/wiki/%D0%98%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-LoginAPI-%D0%B4%D0%BB%D1%8F-%D0%B4%D0%BE%D1%81%D1%82%D1%83%D0%BF%D0%B0-%D0%BA-%D0%BE%D0%B1%D0%BB%D0%B0%D0%BA%D1%83.) .  
Пример использования:
```
headers = {
    "Authorization": "Token {token}"
}
data = {
    'id': '36'
}
print(requests.delete('http://127.0.0.1:8000/api/files/upload', headers=headers, data=data).json())
```

# Загрузка файла
Для получения всех файлов пользователя необходимо отправить `POST`-запрос по адресу: /api/files/upload. В headers записать строку: Authorization Token [{your_token}](https://github.com/Chutchev/Diplom_CLOUD/wiki/%D0%98%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-LoginAPI-%D0%B4%D0%BB%D1%8F-%D0%B4%D0%BE%D1%81%D1%82%D1%83%D0%BF%D0%B0-%D0%BA-%D0%BE%D0%B1%D0%BB%D0%B0%D0%BA%D1%83.).   
Параметры:
file: f (f - является типом Файл)

Пример использования:
```
with open('test.py', 'rb') as f:
    headers = {
        "Authorization": "Token {token}",
    }
    data = {
        'file': f,
    }
    print(requests.post('http://127.0.0.1:8000/api/files/upload', headers=headers, files=data).json())
```