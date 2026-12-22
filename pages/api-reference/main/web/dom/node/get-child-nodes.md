---
title: Получить список детей Node::getChildNodes
description: Метод Node::getChildNodes возвращает список детей узла; при включенном режиме массивов это обычный массив узлов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Node::getChildNodes` возвращает список детей узла.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Node`:

```php
public function getChildNodes()
```

## Возвращаемое значение

Массив узлов в порядке вставки. У узла без детей — пустой массив.

## Особенности

- Режим задает статическое свойство `Node::$isNodeListAsArray`. По умолчанию оно равно `true`, и метод возвращает массив. Не меняйте значение: режим `false` с классом `NodeList` не работает.
- Добавление и удаление элементов в полученном массиве не меняет узел. Сами узлы в массиве те же, что в дереве. Дерево меняют методами [appendChild](append-child.md), [insertBefore](insert-before.md) и [removeChild](remove-child.md).
- Разбор разметки добавляет между тегами текстовые узлы, поэтому детей обычно больше, чем тегов.

## Примеры

**Пример.** Код вставляет два элемента и выводит число детей:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$div = $document->createElement('div');
$div->appendChild($document->createElement('h2'));
$div->appendChild($document->createElement('p'));

echo 'Детей: ', count($div->getChildNodes()), PHP_EOL;
echo 'Массив: ', is_array($div->getChildNodes()) ? 'да' : 'нет', PHP_EOL;
echo 'У пустого элемента: ', count($document->createElement('div')->getChildNodes()), PHP_EOL;
```

Код выведет:

```text
Детей: 2
Массив: да
У пустого элемента: 0
```

## Смотрите также

- [Получить детей массивом Node::getChildNodesArray](get-child-nodes-array.md)
- [Проверить наличие детей Node::hasChildNodes](has-child-nodes.md)
