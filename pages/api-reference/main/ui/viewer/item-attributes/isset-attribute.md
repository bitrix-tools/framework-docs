---
title: Проверить, задан ли атрибут ItemAttributes::issetAttribute
description: Метод ItemAttributes::issetAttribute проверяет, есть ли у файла атрибут с указанным именем.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ItemAttributes::issetAttribute` проверяет, есть ли у файла атрибут. Метод нужен для атрибутов-меток, у которых важно присутствие, а не значение. Например, метка `data-viewer-resized` с пустым значением есть только у изображений, которые не нужно уменьшать.

Сигнатура метода в классе `Bitrix\Main\UI\Viewer\ItemAttributes`:

```php
public function issetAttribute($name)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Задает полное имя атрибута вместе с приставкой `data-` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает `true`, если атрибут задан, в том числе с пустой строкой. Если атрибута нет или его значение — `null`, метод возвращает `false`.

## Особенности

Для имен `data-sources` и `data-actions` метод возвращает `false`, даже если источники и действия заданы. Проверяйте их методами [getSources](get-sources.md) и [getActions](get-actions.md).

## Примеры

**Пример.** Код проверяет метку у двух изображений разного размера:

```php
<?php
use Bitrix\Main\UI\Viewer\ItemAttributes;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach ([800, 4000] as $width)
{
    $file = [
        'ID' => 15,
        'CONTENT_TYPE' => 'image/png',
        'ORIGINAL_NAME' => 'scheme.png',
        'WIDTH' => $width,
        'HEIGHT' => 600,
    ];
    $attributes = ItemAttributes::buildByFileData($file, '/files/15/');

    var_dump($attributes->issetAttribute('data-viewer-resized'));
}
```

Код выведет `bool(true)` и `bool(false)`. Второе изображение шире 1920 пикселей, поэтому класс не добавил метку.

## Смотрите также

- [ItemAttributes::getAttribute](get-attribute.md)
- [ItemAttributes::unsetAttribute](unset-attribute.md)
