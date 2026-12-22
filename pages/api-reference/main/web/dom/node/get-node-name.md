---
title: Получить имя узла Node::getNodeName
description: 'Метод Node::getNodeName возвращает имя узла — тег элемента заглавными буквами, #text для текста, #comment для комментария, #document для документа.'
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Node::getNodeName` возвращает имя узла.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Node`:

```php
public function getNodeName()
```

## Возвращаемое значение

| Тип узла | Значение |
| --- | --- |
| Элемент | Имя тега в верхнем регистре, например `DIV` |
| Текст | `#text` |
| Комментарий | `#comment` |
| Документ | `#document` |

## Особенности

- Имя элемента хранится в верхнем регистре: конструктор элемента приводит к нему имя тега.
- Имя можно заменить методом [setNodeName](set-node-name.md), тогда регистр будет таким, как передан.
- Значение `#document` задает конструктор документа. У документа имя не меняют.

## Примеры

**Пример.** Код выводит имена четырех видов узлов:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();

echo 'Элемент: ', $document->createElement('div')->getNodeName(), PHP_EOL;
echo 'Текст: ', $document->createTextNode('Принят')->getNodeName(), PHP_EOL;
echo 'Комментарий: ', $document->createComment('служебное')->getNodeName(), PHP_EOL;
echo 'Документ: ', $document->getNodeName(), PHP_EOL;
```

Код выведет:

```text
Элемент: DIV
Текст: #text
Комментарий: #comment
Документ: #document
```

## Смотрите также

- [Задать имя узла Node::setNodeName](set-node-name.md)
- [Получить тип узла Node::getNodeType](get-node-type.md)
