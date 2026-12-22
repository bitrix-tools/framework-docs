---
title: Получить следующего соседа Node::getNextSibling
description: Метод Node::getNextSibling возвращает узел, который стоит после текущего в списке детей родителя, или null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Node::getNextSibling` возвращает следующий узел среди детей родителя.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Node`:

```php
public function getNextSibling()
```

## Возвращаемое значение

Следующий узел или `null`, если узел последний или у него нет родителя.

## Особенности

- Метод работает только при заполненном родителе: без него он возвращает `null`.
- Соседа ищут по тождеству объектов, а не по совпадению содержимого.
- Следующим соседом бывает текстовый узел, который добавляет разбор разметки.

## Примеры

**Пример.** Код выводит следующего соседа заголовка и абзаца:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$div = $document->createElement('div');
$h2 = $document->createElement('h2');
$p = $document->createElement('p');
$div->appendChild($h2);
$div->appendChild($p);

echo 'После заголовка: ', $h2->getNextSibling()->getNodeName(), PHP_EOL;
echo 'После абзаца: ', var_export($p->getNextSibling(), true), PHP_EOL;
echo 'Без родителя: ', var_export($document->createElement('div')->getNextSibling(), true), PHP_EOL;
```

Код выведет:

```text
После заголовка: P
После абзаца: NULL
Без родителя: NULL
```

## Смотрите также

- [Получить предыдущего соседа Node::getPreviousSibling](get-previous-sibling.md)
- [Получить список детей Node::getChildNodes](get-child-nodes.md)
