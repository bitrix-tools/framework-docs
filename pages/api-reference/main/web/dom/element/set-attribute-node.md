---
title: Задать узел атрибута Element::setAttributeNode
description: Метод Element::setAttributeNode записывает узел атрибута в элемент и заменяет атрибут с тем же именем.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Element::setAttributeNode` добавляет узел атрибута к элементу.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Element`:

```php
public function setAttributeNode(Attr $attr)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| attr\* | `Attr` | Узел атрибута, созданный методом `createAttribute` у документа |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Узел атрибута кладется в список по своему имени, поэтому атрибут с тем же именем заменяется. Прежний узел из списка исчезает, но родитель у него не сбрасывается.
- Метод назначает узлу атрибута родителя: у него заполняется `getParentNode`.
- Узел атрибута создают у документа, чтобы он получил документ-владельца.

## Примеры

**Пример.** Код заменяет атрибут `id` готовым узлом:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$div = $document->createElement('div');
$div->setAttribute('id', 'order');

$attribute = $document->createAttribute('id', 'order-42');

echo 'Возврат: ', var_export($div->setAttributeNode($attribute), true), PHP_EOL;
echo 'Значение: ', $div->getId(), PHP_EOL;
echo 'Родитель атрибута: ', $attribute->getParentNode() === $div ? 'элемент' : 'нет', PHP_EOL;
```

Код выведет:

```text
Возврат: NULL
Значение: order-42
Родитель атрибута: элемент
```

## Смотрите также

- [Получить узел атрибута Element::getAttributeNode](get-attribute-node.md)
- [Удалить узел атрибута Element::removeAttributeNode](remove-attribute-node.md)
