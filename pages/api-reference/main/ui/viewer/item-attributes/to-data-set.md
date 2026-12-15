---
title: Получить атрибуты для свойства dataset ItemAttributes::toDataSet
description: Метод ItemAttributes::toDataSet возвращает атрибуты просмотрщика массивом с ключами в формате свойства dataset DOM-элемента.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ItemAttributes::toDataSet` возвращает атрибуты просмотрщика массивом с ключами в формате свойства `dataset` DOM-элемента. Например, атрибут `data-viewer-type` получает ключ `viewerType`. Метод нужен, когда элемент создает JavaScript, а PHP только передает ему данные, например в ответе контроллера.

Сигнатура метода в классе `Bitrix\Main\UI\Viewer\ItemAttributes`:

```php
public function toDataSet()
```

## Возвращаемое значение

Метод возвращает ассоциативный массив. Источники видео лежат в ключе `sources`, действия — в ключе `actions`. Оба значения — строки JSON. Если источников или действий нет, ключа тоже нет.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\ArgumentException` | Список действий или источников нельзя преобразовать в JSON, например в нем есть значение `NAN` |

## Особенности

- Метод не экранирует значения для HTML. Экранированными в массиве будут только значения, которые задали методами [setTitle](set-title.md), [setGroupBy](set-group-by.md) и [setTypeClass](set-type-class.md).
- Когда метод строит ключ, он удаляет из имени атрибута каждое вхождение `data-`, а не только первое. Имя `data-metadata-id` превратится в `metaid`. Не используйте в именах своих атрибутов слова, которые заканчиваются на `data`.
- Атрибут без приставки `data-` тоже попадает в массив. Например, для `href` ключ будет `href`.

## Примеры

**Пример.** Код выводит атрибуты документа в формате JSON:

```php
<?php
use Bitrix\Main\UI\Viewer\ItemAttributes;
use Bitrix\Main\Web\Json;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = [
    'ID' => 15,
    'CONTENT_TYPE' => 'application/pdf',
    'ORIGINAL_NAME' => 'contract.pdf',
];
$attributes = ItemAttributes::buildByFileData($file, '/files/15/');
$attributes->setGroupBy('deal-42');

echo Json::encode($attributes->toDataSet(), JSON_UNESCAPED_SLASHES);
```

Код выведет `{"viewer":"","viewerType":"document","src":"/files/15/","viewerGroupBy":"deal-42"}`.

На странице присвойте эти значения элементу вызовом `Object.assign(node.dataset, data)`.

## Смотрите также

- [ItemAttributes::toVueBind](to-vue-bind.md)
- [ItemAttributes::toString](to-string.md)
- [Просмотр файлов ui.viewer](../../../../../ui/ui-viewer.md)
