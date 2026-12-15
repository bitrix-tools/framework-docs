---
title: Получить ширину видео ItemAttributes::getWidth
description: Метод ItemAttributes::getWidth возвращает ширину видео из атрибута data-viewer-width или null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ItemAttributes::getWidth` возвращает ширину плеера, которую задали методом [setWidth](set-width.md). Метод не определяет ширину самого файла и не читает ключ `WIDTH` из данных файла.

Сигнатура метода в классе `Bitrix\Main\UI\Viewer\ItemAttributes`:

```php
public function getWidth(): int | null
```

## Возвращаемое значение

Метод возвращает целое число или `null`, если ширину не задали.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\TypeError` | Код задал атрибут `data-viewer-width` методом `setAttribute`, и PHP не может привести значение, например `640px`, к целому числу |

## Примеры

**Пример.** В данных файла есть ширина, но атрибут еще не задали:

```php
<?php
use Bitrix\Main\UI\Viewer\ItemAttributes;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = [
    'ID' => 15,
    'CONTENT_TYPE' => 'video/mp4',
    'ORIGINAL_NAME' => 'assembly.mp4',
    'WIDTH' => 1920,
];

$attributes = ItemAttributes::buildByFileData($file, '/files/15/');
var_dump($attributes->getWidth());

$attributes->setWidth($file['WIDTH']);
var_dump($attributes->getWidth());
```

Код выведет `NULL` и `int(1920)`.

## Смотрите также

- [ItemAttributes::setWidth](set-width.md)
- [ItemAttributes::getHeight](get-height.md)
