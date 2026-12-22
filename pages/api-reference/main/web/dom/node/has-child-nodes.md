---
title: Проверить наличие детей Node::hasChildNodes
description: Метод Node::hasChildNodes возвращает true, если у узла есть хотя бы один ребенок.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Node::hasChildNodes` проверяет, есть ли у узла дети.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Node`:

```php
public function hasChildNodes()
```

## Возвращаемое значение

`true` — список детей не пуст, `false` — детей нет.

## Особенности

- При включенном режиме массивов метод проверяет список через `empty`, при выключенном — длину списка.
- Метод не учитывает тип детей: текстовый узел и комментарий тоже считаются детьми.
- На нем построена сборка разметки: [getInnerHTML](get-inner-html.md) при отсутствии детей сразу возвращает пустую строку.

## Примеры

**Пример.** Код проверяет пустой элемент и элемент с ребенком:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$div = $document->createElement('div');

echo 'Пустой: ', var_export($div->hasChildNodes(), true), PHP_EOL;

$div->appendChild($document->createElement('p'));

echo 'С ребенком: ', var_export($div->hasChildNodes(), true), PHP_EOL;
```

Код выведет:

```text
Пустой: false
С ребенком: true
```

## Смотрите также

- [Получить список детей Node::getChildNodes](get-child-nodes.md)
- [Получить разметку детей Node::getInnerHTML](get-inner-html.md)
