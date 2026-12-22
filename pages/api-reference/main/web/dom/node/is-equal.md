---
title: Сравнить узлы Node::isEqual
description: Метод Node::isEqual возвращает true, только если передан тот же объект узла; содержимое узлов не сравнивается.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Node::isEqual` проверяет, что передан тот же объект узла.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Node`:

```php
public function isEqual(?Node $node = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| node | `Node`<br>`null` | Узел для сравнения |

## Возвращаемое значение

`true` — передан тот же объект, `false` — другой объект или ничего не передано.

## Особенности

- Сравнение идет по тождеству объектов, а не по содержимому: копия узла с теми же атрибутами и детьми не равна оригиналу.
- Метод принимает `null` и в этом случае возвращает `false`, поэтому проверку можно вызывать без аргумента.
- На нем построен поиск соседей: [getPreviousSibling](get-previous-sibling.md) и [getNextSibling](get-next-sibling.md) находят узел в списке детей родителя именно этим сравнением.

## Примеры

**Пример.** Код сравнивает узел с собой, с копией и с новым узлом:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$div = $document->createElement('div');
$copy = clone $div;

echo 'Тот же объект: ', var_export($div->isEqual($div), true), PHP_EOL;
echo 'Копия: ', var_export($div->isEqual($copy), true), PHP_EOL;
echo 'Другой узел: ', var_export($div->isEqual($document->createElement('div')), true), PHP_EOL;
echo 'Без аргумента: ', var_export($div->isEqual(), true), PHP_EOL;
```

Код выведет:

```text
Тот же объект: true
Копия: false
Другой узел: false
Без аргумента: false
```

## Смотрите также

- [Получить предыдущего соседа Node::getPreviousSibling](get-previous-sibling.md)
- [Получить следующего соседа Node::getNextSibling](get-next-sibling.md)
