---
title: Объединить файлы в группу ItemAttributes::setGroupBy
description: Метод ItemAttributes::setGroupBy задает атрибут data-viewer-group-by, по которому просмотрщик собирает файлы страницы в один список.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ItemAttributes::setGroupBy` задает атрибут `data-viewer-group-by`. Когда пользователь открывает файл, просмотрщик находит на странице все элементы с таким же значением атрибута. Эти файлы можно листать, не закрывая окно.

Сигнатура метода в классе `Bitrix\Main\UI\Viewer\ItemAttributes`:

```php
public function setGroupBy($id)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| id\* | `string` или `int` | Задает идентификатор группы. Он должен быть уникальным на странице, например включать код и ID записи |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает текущий объект. Вызовы можно объединять в цепочку.

## Особенности

- Группа действует в пределах одного документа. Просмотрщик не ищет файлы в соседних фреймах.
- С пустым идентификатором просмотрщик открывает файл отдельно.
- Если пользователь кликнул по файлу с непустым атрибутом `data-viewer-separate-item`, просмотрщик обрабатывает только этот файл, даже если группу задали. Если пользователь открыл другой файл группы, файл с этим атрибутом остается в списке.

## Примеры

**Пример.** Код выводит два вложения одной сделки с общей группой:

```php
<?php
use Bitrix\Main\UI\Viewer\ItemAttributes;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$files = [15 => 'contract.pdf', 16 => 'invoice.pdf'];

foreach ($files as $fileId => $name)
{
    $file = [
        'ID' => $fileId,
        'CONTENT_TYPE' => 'application/pdf',
        'ORIGINAL_NAME' => $name,
    ];
    $attributes = ItemAttributes::buildByFileData($file, '/files/' . $fileId . '/');
    $attributes->setGroupBy('deal-42');

    echo '<a href="#" ' . $attributes . '>' . htmlspecialcharsbx($name) . '</a>' . PHP_EOL;
}
```

Код выведет:

```html
<a href="#" data-viewer="" data-viewer-type="document" data-src="/files/15/" data-viewer-group-by="deal-42" >contract.pdf</a>
<a href="#" data-viewer="" data-viewer-type="document" data-src="/files/16/" data-viewer-group-by="deal-42" >invoice.pdf</a>
```

## Смотрите также

- [ItemAttributes::getGroupBy](get-group-by.md)
- [ItemAttributes::unsetGroupBy](unset-group-by.md)
- [Просмотр файлов ui.viewer](../../../../../ui/ui-viewer.md)
