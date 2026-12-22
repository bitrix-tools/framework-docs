---
title: Получить разметку детей Node::getInnerHTML
description: Метод Node::getInnerHTML возвращает разметку детей узла без самого узла, а у узла без детей — пустую строку.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Node::getInnerHTML` возвращает разметку детей узла.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Node`:

```php
public function getInnerHTML()
```

## Возвращаемое значение

Строка с разметкой детей или пустая строка, если детей нет.

## Особенности

- Пустой узел проверяется первым: метод возвращает пустую строку, не обращаясь к парсеру.
- Разметку каждого ребенка собирает парсер документа, поэтому у узла с детьми, но без документа метод прерывается ошибкой.
- Разметку вместе с самим узлом возвращает [getOuterHTML](get-outer-html.md).

## Примеры

**Пример.** Код выводит разметку детей блока и пустого элемента:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$div = $document->createElement('div');
$h2 = $document->createElement('h2');
$h2->appendChild($document->createTextNode('Заказ №42'));
$p = $document->createElement('p');
$p->appendChild($document->createTextNode('Принят'));
$div->appendChild($h2);
$div->appendChild($p);

echo $div->getInnerHTML(), PHP_EOL;
echo 'У пустого элемента: ', var_export($document->createElement('div')->getInnerHTML(), true), PHP_EOL;
```

Код выведет:

```text
<h2>Заказ №42</h2><p>Принят</p>
У пустого элемента: ''
```

## Смотрите также

- [Получить разметку узла Node::getOuterHTML](get-outer-html.md)
- [Заменить детей разметкой Node::setInnerHTML](set-inner-html.md)
