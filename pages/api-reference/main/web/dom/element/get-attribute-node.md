---
title: Получить узел атрибута Element::getAttributeNode
description: Метод Element::getAttributeNode возвращает узел атрибута по имени или null, если атрибута нет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Element::getAttributeNode` возвращает узел атрибута по имени.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Element`:

```php
public function getAttributeNode($name)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Имя атрибута |

## Возвращаемое значение

Узел `Attr` или `null`, если атрибута с таким именем нет.

## Особенности

- Имя сравнивается точно, с учетом регистра: атрибут `id` не находится по `ID`.
- Если у элемента нет ни одного атрибута, метод сразу возвращает `null`.
- На этом методе построены [setAttribute](set-attribute.md), [getAttribute](get-attribute.md) и [removeAttribute](remove-attribute.md).

## Примеры

**Пример.** Код читает узел атрибута и ищет отсутствующий:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$div = $document->createElement('div');
$div->setAttribute('id', 'order');

$attribute = $div->getAttributeNode('id');

echo 'Имя: ', $attribute->getName(), PHP_EOL;
echo 'Значение: ', $attribute->getValue(), PHP_EOL;
echo 'Нет атрибута: ', var_export($div->getAttributeNode('data-missing'), true), PHP_EOL;
```

Код выведет:

```text
Имя: id
Значение: order
Нет атрибута: NULL
```

## Смотрите также

- [Задать узел атрибута Element::setAttributeNode](set-attribute-node.md)
- [Получить значение атрибута Element::getAttribute](get-attribute.md)
