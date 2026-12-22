---
title: Получить документ узла Node::getOwnerDocument
description: Метод Node::getOwnerDocument возвращает документ, которому принадлежит узел; у документа владельцем считается он сам.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Node::getOwnerDocument` возвращает документ, к которому относится узел.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Node`:

```php
public function getOwnerDocument()
```

## Возвращаемое значение

Объект [Document](../document/index.md) или `null`, если узел создан без документа.

## Особенности

- Узел получает документ при создании: методы `createElement`, `createTextNode`, `createComment` и `createAttribute` записывают его в узел.
- Документ владеет собой: его собственный метод возвращает тот же объект документа.
- Документ нужен узлу для разбора и сборки разметки: [getOuterHTML](get-outer-html.md), [getInnerHTML](get-inner-html.md) и [setInnerHTML](set-inner-html.md) берут у него парсер.
- Вставка в чужой документ запрещена: [appendChild](append-child.md) и [insertBefore](insert-before.md) сравнивают документы узлов и выбрасывают `DomException`.

## Примеры

**Пример.** Код выводит класс документа элемента и проверяет, что владельцем документа служит он сам:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$div = $document->createElement('div');

echo 'Класс документа: ', get_class($div->getOwnerDocument()), PHP_EOL;
echo 'Тот же объект: ', $div->getOwnerDocument() === $document ? 'да' : 'нет', PHP_EOL;
echo 'Документ владеет собой: ',
    $document->getOwnerDocument() === $document ? 'да' : 'нет',
    PHP_EOL;
```

Код выведет:

```text
Класс документа: Bitrix\Main\Web\DOM\Document
Тот же объект: да
Документ владеет собой: да
```

## Смотрите также

- [Задать документ узла Node::setOwnerDocument](set-owner-document.md)
- [Document — разбор и сборка HTML](../document/index.md)
