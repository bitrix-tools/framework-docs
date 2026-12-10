---
title: Закодировать данные в JSON JWT::jsonEncode
description: Метод JWT::jsonEncode кодирует массив или объект в JSON и при ошибке выбрасывает DomainException.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `JWT::jsonEncode` кодирует значение в JSON функцией `json_encode` без дополнительных флагов. Метод [encode](encode.md) вызывает его для заголовка и данных токена. В отличие от `json_encode`, при ошибке метод выбрасывает исключение.

Сигнатура метода в классе `Bitrix\Main\Web\JWT`:

```php
public static function jsonEncode($input)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| input\* | `array` или `object` | Задает данные для кодирования |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает строку JSON.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\DomainException` | Данные нельзя закодировать в JSON, например строка содержит недопустимые символы UTF-8. Текст сообщения описывает ошибку, например `Malformed UTF-8 characters` |

## Особенности

Метод не передает флаги в `json_encode`, поэтому кириллицу он кодирует последовательностями `\uXXXX`, а символ `/` экранирует как `\/`. Для другого формата используйте [Json::encode](../json/encode.md).

## Примеры

**Пример.** Код кодирует массив с кириллицей и адресом:

```php
<?php
use Bitrix\Main\Web\JWT;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo JWT::jsonEncode(['name' => 'Анна', 'url' => '/api/']);
```

Код выведет `{"name":"\u0410\u043d\u043d\u0430","url":"\/api\/"}`.

## Смотрите также

- [JWT::jsonDecode](json-decode.md)
- [Json::encode](../json/encode.md)
