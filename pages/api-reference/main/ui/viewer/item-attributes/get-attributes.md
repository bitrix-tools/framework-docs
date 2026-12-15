---
title: Получить все атрибуты ItemAttributes::getAttributes
description: Метод ItemAttributes::getAttributes возвращает массив атрибутов просмотрщика без источников видео и действий.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ItemAttributes::getAttributes` возвращает все атрибуты, которые класс и ваш код задали для файла. Для вывода в разметку используйте методы [toString](to-string.md), [toDataSet](to-data-set.md) или [toVueBind](to-vue-bind.md). Они добавляют источники и действия.

Сигнатура метода в классе `Bitrix\Main\UI\Viewer\ItemAttributes`:

```php
public function getAttributes()
```

## Возвращаемое значение

Метод возвращает массив, в котором ключ — полное имя атрибута, а значение — то, что сохранил объект. Атрибуты идут в порядке добавления. Атрибуты `data-viewer`, `data-viewer-type` и `data-src` есть сразу после создания объекта.

## Особенности

Изменения в полученном массиве не влияют на объект. Чтобы изменить атрибуты, вызовите [setAttribute](set-attribute.md) или [unsetAttribute](unset-attribute.md).

## Примеры

**Пример.** Код добавляет действие и сравнивает имена атрибутов в двух массивах:

```php
<?php
use Bitrix\Main\UI\Viewer\ItemAttributes;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$attributes = ItemAttributes::buildAsUnknownType('/files/15/');
$attributes->addAction(['type' => 'info']);

echo implode(', ', array_keys($attributes->getAttributes())) . PHP_EOL;
echo implode(', ', array_keys($attributes->toVueBind())) . PHP_EOL;
```

Код выведет:

```text
data-viewer, data-viewer-type, data-src
data-viewer, data-viewer-type, data-src, data-actions
```

## Смотрите также

- [ItemAttributes::getAttribute](get-attribute.md)
- [ItemAttributes::toVueBind](to-vue-bind.md)
- [ItemAttributes::getActions](get-actions.md)
- [ItemAttributes::getSources](get-sources.md)
