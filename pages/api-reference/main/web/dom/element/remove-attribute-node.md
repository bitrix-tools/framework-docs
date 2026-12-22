---
title: Удалить узел атрибута Element::removeAttributeNode
description: Метод Element::removeAttributeNode удаляет атрибут по имени узла и сбрасывает узлу родителя.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Element::removeAttributeNode` удаляет атрибут элемента.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Element`:

```php
public function removeAttributeNode(Attr $oldNode)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| oldNode\* | `Attr` | Узел атрибута, который удаляется |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Атрибут ищут по имени узла: важно имя, а не тот объект, который лежит в элементе. Узел с тем же именем удалит атрибут, даже если это другой объект.
- После удаления `getParentNode` у переданного объекта возвращает `null`. Если в элементе лежал другой объект с тем же именем, у него родитель не сбрасывается.
- Если у элемента нет атрибутов, метод ничего не делает.
- Для удаления по имени удобнее [removeAttribute](remove-attribute.md).

## Примеры

**Пример.** Код удаляет атрибут узлом и проверяет его родителя:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$div = $document->createElement('div');
$div->setAttribute('id', 'order');

$attribute = $div->getAttributeNode('id');
$div->removeAttributeNode($attribute);

echo 'Атрибут: ', var_export($div->getId(), true), PHP_EOL;
echo 'Родитель узла: ', var_export($attribute->getParentNode(), true), PHP_EOL;
```

Код выведет:

```text
Атрибут: NULL
Родитель узла: NULL
```

## Смотрите также

- [Удалить атрибут Element::removeAttribute](remove-attribute.md)
- [Задать узел атрибута Element::setAttributeNode](set-attribute-node.md)
