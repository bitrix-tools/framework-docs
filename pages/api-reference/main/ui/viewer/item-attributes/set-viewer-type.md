---
title: Задать тип просмотрщика ItemAttributes::setViewerType
description: Метод ItemAttributes::setViewerType заменяет тип просмотрщика, который класс выбрал по данным файла.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ItemAttributes::setViewerType` задает атрибут `data-viewer-type` и заменяет тип, который класс выбрал при создании объекта. Вызывайте метод, если MIME-тип файла записан неточно или ваш JS-класс сам показывает файл.

Сигнатура метода в классе `Bitrix\Main\UI\Viewer\ItemAttributes`:

```php
public function setViewerType(string $type): self
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| type\* | `string` | Задает код типа. Встроенные коды расширения `ui.viewer` — `image`, `video`, `audio`, `document`, `code`, `plainText`, `markdown` и `unknown` |

## Возвращаемое значение

Метод возвращает текущий объект. Вызовы можно объединять в цепочку.

## Особенности

- Метод не проверяет, есть ли такой тип и подходит ли он файлу. Для незнакомого кода просмотрщик берет класс, который задал метод [setTypeClass](set-type-class.md). Если класс не задали, просмотрщик показывает заглушку.
- Метод не меняет другие атрибуты. Если класс добавил изображению атрибут `data-viewer-resized`, он останется и после смены типа.
- Класс ограничивает размер текстовых файлов, только когда сам выбирает тип. Тип `code` из `setViewerType` действует для файла любого размера.

## Примеры

**Пример.** MIME-тип и расширение файла не указывают на текст. Код сам задает просмотр в виде текста:

```php
<?php
use Bitrix\Main\UI\Viewer\ItemAttributes;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = [
    'ID' => 15,
    'CONTENT_TYPE' => 'application/octet-stream',
    'ORIGINAL_NAME' => 'import.demo',
];
$attributes = ItemAttributes::buildByFileData($file, '/files/15/');
echo $attributes->getViewerType() . ' ';

$attributes->setViewerType('code');
echo $attributes->getViewerType();
```

Код выведет `unknown code`.

## Смотрите также

- [ItemAttributes::getViewerType](get-viewer-type.md)
- [ItemAttributes::setTypeClass](set-type-class.md)
- [Просмотр файлов ui.viewer](../../../../../ui/ui-viewer.md)
