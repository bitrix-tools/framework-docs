---
title: Получить значение узла Node::getNodeValue
description: 'Метод Node::getNodeValue возвращает значение узла: текст для текстового узла и комментария, null для элемента и документа.'
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Node::getNodeValue` возвращает значение узла.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Node`:

```php
public function getNodeValue()
```

## Возвращаемое значение

| Тип узла | Значение |
| --- | --- |
| Текст | Строка текста |
| Комментарий | Текст комментария без символов `<!--` и `-->` |
| Элемент, документ | `null` |

## Особенности

- Значение задает разбор разметки или конструктор узла. У текста и комментария его меняет метод `setNodeValue`, в самом `Node` такого метода нет.
- У элемента текст не хранится в значении: его собирает [getTextContent](get-text-content.md), а у элемента этот метод переопределен.
- Комментарий получает значение без обрамления: для `<!-- служебное -->` значение равно ` служебное ` вместе с пробелами по краям.

## Примеры

**Пример.** Код выводит значения текста, комментария и элемента:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();

echo 'Текст: ', var_export($document->createTextNode('Принят')->getNodeValue(), true), PHP_EOL;
echo 'Комментарий: ', var_export($document->createComment('служебное')->getNodeValue(), true), PHP_EOL;
echo 'Элемент: ', var_export($document->createElement('div')->getNodeValue(), true), PHP_EOL;
```

Код выведет:

```text
Текст: 'Принят'
Комментарий: 'служебное'
Элемент: NULL
```

## Смотрите также

- [Получить текстовое содержимое Node::getTextContent](get-text-content.md)
- [Получить имя узла Node::getNodeName](get-node-name.md)
