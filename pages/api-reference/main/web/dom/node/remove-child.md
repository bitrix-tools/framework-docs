---
title: Удалить ребенка Node::removeChild
description: Метод Node::removeChild убирает узел из списка детей, сбрасывает ему родителя и возвращает удаленный узел.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Node::removeChild` удаляет узел из детей.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Node`:

```php
public function removeChild(Node $oldChild)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| oldChild\* | `Node` | Узел, который удаляется из списка детей |

## Возвращаемое значение

Удаленный узел. Он остается в памяти, но родителя у него больше нет.

## Особенности

- Узел ищут по тождеству объектов: другой узел с таким же тегом и содержимым не подходит.
- Если узла нет среди детей, метод выбрасывает `DomException` с кодом `NOT_FOUND_ERR`.
- Удаление сбрасывает родителя, поэтому [getParentNode](get-parent-node.md) возвращает `null`, а [getPreviousSibling](get-previous-sibling.md) и [getNextSibling](get-next-sibling.md) не находят соседей.
- Метод удаляет только узел из списка: файлы, записи и другие данные он не трогает.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `DomException` | Узел не найден среди детей, код `NOT_FOUND_ERR` |

## Примеры

**Пример.** Код удаляет абзац и повторяет удаление:

```php
<?php
use Bitrix\Main\Web\DOM\Document;
use Bitrix\Main\Web\DOM\DomException;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$div = $document->createElement('div');
$p = $document->createElement('p');
$div->appendChild($p);

echo 'Возврат: ', $div->removeChild($p)->getNodeName(), PHP_EOL;
echo 'Детей: ', count($div->getChildNodes()), PHP_EOL;
echo 'Родитель абзаца: ', var_export($p->getParentNode(), true), PHP_EOL;

try
{
    $div->removeChild($p);
}
catch (DomException $exception)
{
    echo 'Повтор: ', $exception->getMessage(), PHP_EOL;
}
```

Код выведет:

```text
Возврат: P
Детей: 0
Родитель абзаца: NULL
Повтор: Node not found in childList
```

## Смотрите также

- [Добавить ребенка Node::appendChild](append-child.md)
- [Заменить ребенка Node::replaceChild](replace-child.md)
