---
title: Получить тег отслеживания Tracking::getTag
description: Метод Tracking::getTag собирает тег из идентификатора модуля и полей получателя. Тег уходит в параметре tag адресов отслеживания.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Tracking::getTag` собирает тег, который связывает письмо с модулем и полями получателя. Тег передается в параметре `tag` адресов прочтения и перехода.

Сигнатура метода в классе `Bitrix\Main\Mail\Tracking`:

```php
public static function getTag($moduleId, $fields)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| moduleId\* | `string` | Идентификатор модуля, который отправил письмо |
| fields\* | `array` | Поля получателя, которые получит обработчик события |

## Возвращаемое значение

Строка тега в формате `<модуль>.<данные>`. Данные — массив полей после `json_encode` и `base64_encode`.

## Особенности

Точки в идентификаторе модуля метод заменяет двумя дефисами. Метод [parseTag](parse-tag.md) возвращает их обратно. Без замены точка стала бы разделителем тега.

## Примеры

**Пример.** Код собирает тег для модуля `sender` и поля с идентификатором получателя:

```php
<?php
use Bitrix\Main\Mail\Tracking;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo Tracking::getTag('sender', ['RECIPIENT_ID' => 42]);
```

Код выведет `sender.eyJSRUNJUElFTlRfSUQiOjQyfQ==`.

## Смотрите также

- [parseTag](parse-tag.md)
- [getSignedTag](get-signed-tag.md)
