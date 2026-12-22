---
title: Получить родительский элемент Element::getParentElement
description: Метод Element::getParentElement объявлен для родительского элемента, но всегда возвращает null; родителя возвращает Node::getParentNode.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Element::getParentElement` объявлен для родительского элемента, но всегда возвращает `null`. Родителя возвращает [getParentNode](../node/get-parent-node.md).

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Element`:

```php
public function getParentElement()
```

## Возвращаемое значение

Всегда `null`. Свойство заполняет защищенный метод `setParentElement`, а классы разбора HTML его не вызывают.

## Особенности

- Родителя берите у метода [getParentNode](../node/get-parent-node.md): он возвращает узел, который заполняет вставка.
- Значение не появляется и после вставки: у абзаца, вставленного в блок, метод возвращает `null`.

## Примеры

**Пример.** Код сравнивает оба метода у вставленного абзаца:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$div = $document->createElement('div');
$p = $document->createElement('p');
$div->appendChild($p);

echo 'У абзаца: ', var_export($p->getParentElement(), true), PHP_EOL;
echo 'Родительский узел: ', $p->getParentNode()->getNodeName(), PHP_EOL;
```

Код выведет:

```text
У абзаца: NULL
Родительский узел: DIV
```

## Смотрите также

- [Получить родителя Node::getParentNode](../node/get-parent-node.md)
- [Element — элемент HTML](index.md)
