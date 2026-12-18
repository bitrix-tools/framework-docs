---
title: Разобрать тег отслеживания Tracking::parseTag
description: Метод Tracking::parseTag возвращает идентификатор модуля и поля получателя из тега. Вложенные объекты полей остаются объектами stdClass.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Tracking::parseTag` разбирает тег на идентификатор модуля и поля получателя. Его вызывают методы, которые принимают тег из параметров запроса.

Сигнатура метода в классе `Bitrix\Main\Mail\Tracking`:

```php
public static function parseTag($tag)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| tag\* | `string` | Тег, собранный методом [getTag](get-tag.md) |

## Возвращаемое значение

Массив с ключами `MODULE_ID` и `FIELDS`.

| Ключ | Тип | Описание |
| --- | --- | --- |
| MODULE_ID | `string` | Идентификатор модуля, в котором двойные дефисы заменены на точки |
| FIELDS | `array` | Поля получателя из тега |

## Особенности

Первый фрагмент тега до точки метод считает идентификатором модуля, остальные фрагменты склеивает и декодирует из base64.

Метод приводит результат `json_decode` к массиву. Верхний уровень полей становится массивом, вложенные объекты остаются объектами `stdClass`.

Если данные тега не декодируются, ключ `FIELDS` содержит пустой массив.

## Примеры

**Пример.** Код собирает тег с вложенным полем `MESSAGE` и выводит разобранные значения:

```php
<?php
use Bitrix\Main\Mail\Tracking;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$tag = Tracking::getTag('sender', [
    'RECIPIENT_ID' => 42,
    'MESSAGE' => ['ID' => 7],
]);

$data = Tracking::parseTag($tag);

echo $data['MODULE_ID'] . PHP_EOL;
echo $data['FIELDS']['RECIPIENT_ID'] . PHP_EOL;
echo get_class($data['FIELDS']['MESSAGE']) . PHP_EOL;
echo $data['FIELDS']['MESSAGE']->ID . PHP_EOL;
```

Код выведет:

```text
sender
42
stdClass
7
```

## Смотрите также

- [getTag](get-tag.md)
- [parseSignedTag](parse-signed-tag.md)
