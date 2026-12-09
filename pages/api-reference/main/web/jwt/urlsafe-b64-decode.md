---
title: Декодировать строку base64url JWT::urlsafeB64Decode
description: Метод JWT::urlsafeB64Decode декодирует строку base64url, в том числе без завершающих знаков =.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `JWT::urlsafeB64Decode` декодирует строку base64url — вариант base64, в котором вместо `+` и `/` стоят `-` и `_`. Метод [decode](decode.md) вызывает его для каждой части токена.

Сигнатура метода в классе `Bitrix\Main\Web\JWT`:

```php
public static function urlsafeB64Decode($input)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| input\* | `string` | Задает строку base64url. Завершающие знаки `=` можно не указывать |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает результат `base64_decode` в нестрогом режиме: декодированную строку или `false`. Строку из недопустимых символов метод не отклоняет, поэтому проверяйте результат по смыслу, например разбором JSON.

## Особенности

Метод дополняет строку знаками `=` до длины, кратной четырем, заменяет `-` на `+` и `_` на `/` и вызывает `base64_decode` без строгого режима.

## Примеры

**Пример.** Код декодирует первую часть токена — заголовок:

```php
<?php
use Bitrix\Main\Web\JWT;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo JWT::urlsafeB64Decode('eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9');
```

Код выведет `{"typ":"JWT","alg":"HS256"}`.

## Смотрите также

- [JWT::urlsafeB64Encode](urlsafe-b64-encode.md)
- [JWT::jsonDecode](json-decode.md)
