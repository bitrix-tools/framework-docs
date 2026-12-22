---
title: Получить предыдущего соседа Node::getPreviousSibling
description: Метод Node::getPreviousSibling возвращает узел, который стоит перед текущим в списке детей родителя, или null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Node::getPreviousSibling` возвращает предыдущий узел среди детей родителя.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Node`:

```php
public function getPreviousSibling()
```

## Возвращаемое значение

Предыдущий узел или `null`, если узел первый или у него нет родителя.

## Особенности

- Метод работает только при заполненном родителе: без него он сразу возвращает `null`, даже если узел где-то вставлен.
- Соседа сравнивают по тождеству объектов: узел ищут в списке детей родителя через `isEqual`.
- Предыдущим соседом бывает текстовый узел: разбор разметки ставит текстовые узлы между тегами.
- Если узел вставлен в список дважды, метод вернет соседа перед первым вхождением.

## Примеры

**Пример.** Код выводит соседей заголовка и абзаца:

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

echo 'Перед абзацем: ', $p->getPreviousSibling()->getNodeName(), PHP_EOL;
echo 'Перед заголовком: ', var_export($h2->getPreviousSibling(), true), PHP_EOL;
echo 'Без родителя: ', var_export($document->createElement('div')->getPreviousSibling(), true), PHP_EOL;
```

Код выведет:

```text
Перед абзацем: H2
Перед заголовком: NULL
Без родителя: NULL
```

## Смотрите также

- [Получить следующего соседа Node::getNextSibling](get-next-sibling.md)
- [Получить родителя Node::getParentNode](get-parent-node.md)
