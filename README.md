<!DOCTYPE html>
<html>
<head>
    <style>
        pre {
        }
    </style>
</head>
<body>
    <pre id="jsonData"></pre>

    <script>
        // Пример JSON-данных (в реальности вы бы подставляли сюда свой объект или загружали извне)
        const data = [
            {
        "logo": "red",
        "id": "1",
        "status": "", 
        "online": "700", 
        "maxonline": "1000", 
        "color": "ff0000", 
        "x2": "true", 
        "key": "1424", 
        "name": "RUSSIA", 
        "firstname": "RED", 
        "secondname": "", 
        "url": "red.blackrussia.online", 
        "ip": "80.242.59.112",
        "port": "7241"
            }
        ];

        // Преобразуем объект в строку с отступами (2 пробела)
        const formattedJson = JSON.stringify(data, null, 2);

        // Вставляем результат в тег <pre>
        document.getElementById('jsonData').innerHTML = formattedJson;
    </script>
</body>
</html>
