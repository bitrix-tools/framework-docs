---
title: Получить атрибуты массивом Element::getAttributesArray
description: Метод Element::getAttributesArray возвращает атрибуты элемента массивом «имя => Attr».
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Element::getAttributesArray` возвращает атрибуты элемента массивом.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Element`:

```php
public function getAttributesArray()
```

## Возвращаемое значение

Массив «имя => `Attr`». `Attr` — узел атрибута, у него есть методы `getName` и `getValue`.

## Особенности

- При включенном режиме `Node::$isNodeListAsArray` метод возвращает тот же массив, что и `Node::getAttributes`.
- Ключи массива — имена атрибутов в нижнем регистре.
- Значение читают у объекта `Attr`, а не из массива напрямую.

## Примеры

**Пример.** Код выводит имена атрибутов и одно значение:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$div = $document->createElement('div');
$div->setAttribute('id', 'order');
$div->setAttribute('class', 'card');

$attributes = $div->getAttributesArray();

echo 'Имена: ', implode(',', array_keys($attributes)), PHP_EOL;
echo 'Значение: ', $attributes['class']->getValue(), PHP_EOL;
```

Код выведет:

```text
Имена: id,class
Значение: card
```

## Смотрите также

- [Получить атрибуты Node::getAttributes](../node/get-attributes.md)
- [Задать узел атрибута Element::setAttributeNode](set-attribute-node.md)
