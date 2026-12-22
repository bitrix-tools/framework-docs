---
title: Получить дерево массивом Node::toArray
description: Метод Node::toArray возвращает узел вложенным массивом с типом, именем, текстом, атрибутами и детьми.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Node::toArray` представляет узел массивом, который удобно отдать в JSON.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Node`:

```php
public function toArray()
```

## Возвращаемое значение

| Ключ | Значение |
| --- | --- |
| `nodeType` | Тип узла числом |
| `nodeName` | Имя узла |
| `textContent` | Текстовое содержимое |
| `attributesCount` | Число атрибутов |
| `attributes` | Атрибуты в виде «имя => значение» |
| `childNodesCount` | Число детей |
| `childNodes` | Дети, каждый в таком же виде |

## Особенности

- Метод обходит все дерево рекурсивно, поэтому на большом документе массив получается крупным.
- Атрибуты собираются из объектов `Attr` методом `toArray`: в результат попадают имена и значения, без служебных полей узла.
- У атрибута `Attr` метод переопределен и возвращает массив `[имя => значение]`.
- Число атрибутов считается по длине собранного массива, а не по списку атрибутов узла.
- Для JSON включайте `JSON_UNESCAPED_UNICODE`, иначе кириллица уйдет в виде последовательностей `\u`.

## Примеры

**Пример.** Код выводит дерево блока с заголовком в JSON:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$div = $document->createElement('div');
$div->setAttribute('id', 'order');
$h2 = $document->createElement('h2');
$h2->appendChild($document->createTextNode('Заказ №42'));
$div->appendChild($h2);

echo json_encode($div->toArray(), JSON_UNESCAPED_UNICODE), PHP_EOL;
```

Код выведет:

```text
{"nodeType":1,"nodeName":"DIV","textContent":"Заказ №42","attributesCount":1,"attributes":{"id":"order"},"childNodesCount":1,"childNodes":[{"nodeType":1,"nodeName":"H2","textContent":"Заказ №42","attributesCount":0,"attributes":[],"childNodesCount":1,"childNodes":[{"nodeType":3,"nodeName":"#text","textContent":"Заказ №42","attributesCount":0,"attributes":[],"childNodesCount":0,"childNodes":[]}]}]}
```

## Смотрите также

- [Получить разметку узла Node::getOuterHTML](get-outer-html.md)
- [Node — базовый узел дерева HTML](index.md)
