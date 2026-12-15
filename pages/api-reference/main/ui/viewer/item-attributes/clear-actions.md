---
title: Удалить все действия ItemAttributes::clearActions
description: Метод ItemAttributes::clearActions удаляет все действия с файлом. В меню просмотрщика не остается добавленных пунктов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ItemAttributes::clearActions` удаляет все действия, которые добавили методом [addAction](add-action.md). Метод нужен, когда атрибуты подготовил другой код, а файл можно только смотреть. Например, так модуль Диск готовит файлы для окна выбора.

Сигнатура метода в классе `Bitrix\Main\UI\Viewer\ItemAttributes`:

```php
public function clearActions(): self
```

## Возвращаемое значение

Метод возвращает текущий объект. Вызовы можно объединять в цепочку.

## Особенности

- Метод не удаляет отдельное действие. Чтобы убрать одно действие, получите список методом [getActions](get-actions.md), вызовите `clearActions` и добавьте нужные действия заново.
- Кнопка скачивания остается и ведет на адрес из `data-src`. Чтобы скрыть ее, вызовите `setAttribute('data-viewer-download-disabled', 'true')`.
- Метод меняет только разметку. Права на изменение и удаление файла проверяйте на сервере.

## Примеры

**Пример.** Код оставляет файлу одно действие вместо двух:

```php
<?php
use Bitrix\Main\UI\Viewer\ItemAttributes;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$attributes =
    ItemAttributes::buildAsUnknownType('/files/15/')
        ->addAction(['type' => 'edit', 'href' => '/files/15/edit/'])
        ->addAction(['type' => 'delete', 'href' => '/files/15/delete/'])
;

$attributes
    ->clearActions()
    ->addAction(['type' => 'info', 'href' => '/files/15/info/'])
;

echo $attributes->toDataSet()['actions'];
```

Код выведет `[{"type":"info","href":"\/files\/15\/info\/"}]`.

## Смотрите также

- [ItemAttributes::addAction](add-action.md)
- [ItemAttributes::getActions](get-actions.md)
