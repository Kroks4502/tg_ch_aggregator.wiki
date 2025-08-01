# Поле data::jsonb
`dict[key, dict[key, dict]]`
```json
{
  "first_message":   {
    "source": {...},    // Сообщение из источника
    "category": {...},  // Сообщение в категории
    "exception": {  // Ожидаемое исключение возникшее при обработке
      "name": "",      // Имя исключения
      "level": "",
      "text": "",      // Описание исключения
      "kwargs": "",
      "operation": ""  // Тип операции NEW, EDIT, DELETE
    }
  },
  "last_message_without_error": {
    "source": {...},
    "category": {...}
  },
  "last_message_with_error": {
    "source": {...},
    "exception": {
      "name": "",
      "level": "",
      "text": "",
      "kwargs": "",
      "operation": ""
    }
  }
}
```
