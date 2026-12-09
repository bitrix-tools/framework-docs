---
title: Закодировать строку в base64url JWT::urlsafeB64Encode
description: Метод JWT::urlsafeB64Encode кодирует строку в base64url и удаляет завершающие знаки =.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `JWT::urlsafeB64Encode` кодирует строку в base64url. Результат можно передать в URL и в HTTP-заголовке без экранирования. Метод [encode](encode.md) вызывает его для каждой части токена.

Сигнатура метода в классе `Bitrix\Main\Web\JWT`:

```php
public static function urlsafeB64Encode($input)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| input\* | `string` | Задает строку для кодирования, в том числе двоичные данные |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает строку base64, в которой `+` заменен на `-`, `/` — на `_`, а знаки `=` удалены.

## Примеры

**Пример.** Код кодирует строку с кириллицей:

```php
<?php
use Bitrix\Main\Web\JWT;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo JWT::urlsafeB64Encode('Привет');
```

Код выведет `0J_RgNC40LLQtdGC`. Функция `base64_encode` для той же строки вернула бы `0J/RgNC40LLQtdGC`.

## Смотрите также

- [JWT::urlsafeB64Decode](urlsafe-b64-decode.md)
- [JWT::sign](sign.md)
