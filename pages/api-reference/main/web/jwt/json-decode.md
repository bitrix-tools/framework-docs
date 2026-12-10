---
title: Разобрать JSON в объект JWT::jsonDecode
description: Метод JWT::jsonDecode разбирает строку JSON в объект PHP, большие целые числа возвращает строками, при ошибке выбрасывает DomainException.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `JWT::jsonDecode` разбирает строку JSON в значение PHP. Метод [decode](decode.md) вызывает его для заголовка и данных токена. В отличие от `json_decode`, при ошибке метод выбрасывает исключение.

Сигнатура метода в классе `Bitrix\Main\Web\JWT`:

```php
public static function jsonDecode($input)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| input\* | `string` | Задает строку JSON |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает объект JSON как `\stdClass`, а не как ассоциативный массив. Для строки `null` метод возвращает `null`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\DomainException` | Строка не разбирается как JSON. Текст сообщения описывает ошибку, например `Syntax error, malformed JSON` |

## Особенности

Метод передает в `json_decode` флаг `JSON_BIGINT_AS_STRING`, поэтому целое число, которое не помещается в `int`, становится строкой.

Если в PHP задана константа `JSON_C_VERSION` и PHP 64-битный, флаг не передается. Вместо него метод берет в кавычки числа из 18 и более цифр, которые стоят после `:`. Значение поля объекта из 18 цифр тогда тоже станет строкой, а большое число внутри списка — числом `float`.

## Примеры

**Пример.** Код разбирает JSON и читает свойство объекта:

```php
<?php
use Bitrix\Main\Web\JWT;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$data = JWT::jsonDecode('{"user_id":123,"order":12345678901234567890}');

echo $data->user_id . PHP_EOL;
var_dump($data->order);
```

Код выведет `123` и `string(20) "12345678901234567890"`.

## Смотрите также

- [JWT::jsonEncode](json-encode.md)
- [Json::decode](../json/decode.md)
