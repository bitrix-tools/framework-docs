---
title: Получить список действий ItemAttributes::getActions
description: Метод ItemAttributes::getActions возвращает массив действий, которые добавили методом addAction.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ItemAttributes::getActions` возвращает действия массивом PHP, а не строкой JSON. По этому массиву код может проверить, добавили ли уже нужное действие, чтобы пункт меню не повторялся.

Сигнатура метода в классе `Bitrix\Main\UI\Viewer\ItemAttributes`:

```php
public function getActions()
```

## Возвращаемое значение

Метод возвращает список массивов в порядке добавления. Каждый массив — описание, которое передали в [addAction](add-action.md). В описании нет текстов и адресов, которые просмотрщик подставляет сам. Если действий нет, метод возвращает пустой массив.

## Особенности

Объект хранит действия отдельно от атрибутов. Если собираете разметку из массива [getAttributes](get-attributes.md), добавьте `data-actions` сами или используйте [toVueBind](to-vue-bind.md).

## Примеры

**Пример.** Код добавляет действие `info`, только если его еще нет:

```php
<?php
use Bitrix\Main\UI\Viewer\ItemAttributes;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$attributes = ItemAttributes::buildAsUnknownType('/files/15/')->addAction(['type' => 'info']);

$types = array_column($attributes->getActions(), 'type');
if (!in_array('info', $types, true))
{
    $attributes->addAction(['type' => 'info']);
}

echo count($attributes->getActions());
```

Код выведет `1`.

## Смотрите также

- [ItemAttributes::addAction](add-action.md)
- [ItemAttributes::clearActions](clear-actions.md)
- [ItemAttributes::toVueBind](to-vue-bind.md)
