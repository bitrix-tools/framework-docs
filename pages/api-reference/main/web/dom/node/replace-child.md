---
title: Заменить ребенка Node::replaceChild
description: 'Метод Node::replaceChild не реализован: он всегда выбрасывает DomException с текстом Not implemented и дерево не меняет.'
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Node::replaceChild` объявлен, но замену узла не выполняет.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Node`:

```php
public function replaceChild(Node $newChild, Node $oldChild)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| newChild\* | `Node` | Узел, который должен встать на место |
| oldChild\* | `Node` | Узел, который заменяется |

## Возвращаемое значение

Метод ничего не возвращает: он всегда выбрасывает исключение.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `DomException` | Любой вызов, текст сообщения `Not implemented` |

## Особенности

- Тело метода состоит из одного оператора `throw`, поэтому проверок документов и вхождения узлов не выполняется.
- Чтобы заменить узел, вставьте новый перед старым методом [insertBefore](insert-before.md), затем удалите старый методом [removeChild](remove-child.md).
- Тот же текст `Not implemented` выбрасывает [toString](to-string.md).

## Примеры

**Пример.** Код вызывает метод и проверяет, что дерево не изменилось:

```php
<?php
use Bitrix\Main\Web\DOM\Document;
use Bitrix\Main\Web\DOM\DomException;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$div = $document->createElement('div');
$div->appendChild($document->createElement('h2'));

try
{
    $div->replaceChild($document->createElement('p'), $div->getFirstChild());
}
catch (DomException $exception)
{
    echo 'Исключение: ', $exception->getMessage(), PHP_EOL;
    echo 'Первый ребенок: ', $div->getFirstChild()->getNodeName(), PHP_EOL;
}
```

Код выведет:

```text
Исключение: Not implemented
Первый ребенок: H2
```

## Смотрите также

- [Удалить ребенка Node::removeChild](remove-child.md)
- [Вставить ребенка перед другим Node::insertBefore](insert-before.md)
