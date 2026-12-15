---
title: Получить высоту видео ItemAttributes::getHeight
description: Метод ItemAttributes::getHeight возвращает высоту видео из атрибута data-viewer-height или null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ItemAttributes::getHeight` возвращает высоту плеера, которую задали методом [setHeight](set-height.md). Вместе с [getWidth](get-width.md) метод помогает проверить, что заданы обе стороны. Если задана только одна сторона, просмотрщик не изменит размер плеера.

Сигнатура метода в классе `Bitrix\Main\UI\Viewer\ItemAttributes`:

```php
public function getHeight(): int | null
```

## Возвращаемое значение

Метод возвращает целое число или `null`, если высоту не задали.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\TypeError` | Код задал атрибут `data-viewer-height` методом `setAttribute`, и PHP не может привести значение, например `auto`, к целому числу |

## Примеры

**Пример.** Код задает высоту, если известна только ширина:

```php
<?php
use Bitrix\Main\UI\Viewer\ItemAttributes;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = [
    'ID' => 15,
    'CONTENT_TYPE' => 'video/mp4',
    'ORIGINAL_NAME' => 'assembly.mp4',
];

$attributes = ItemAttributes::buildByFileData($file, '/files/15/')->setWidth(1280);

if ($attributes->getWidth() !== null && $attributes->getHeight() === null)
{
    $attributes->setHeight(720);
}

var_dump($attributes->getHeight());
```

Код выведет `int(720)`.

## Смотрите также

- [ItemAttributes::setHeight](set-height.md)
- [ItemAttributes::getWidth](get-width.md)
