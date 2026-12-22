---
title: Получить разметку узла Node::getOuterHTML
description: Метод Node::getOuterHTML возвращает разметку узла вместе с детьми, собранную парсером документа-владельца.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Node::getOuterHTML` возвращает разметку узла с его детьми.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Node`:

```php
public function getOuterHTML()
```

## Возвращаемое значение

Строка с открывающим тегом, детьми и закрывающим тегом. Для текстового узла — текст с экранированием, а внутри `script` и `style` — без него.

## Особенности

- Разметку собирает парсер документа, которому принадлежит узел. Имя тега выводится в нижнем регистре. Элемент без детей, например созданный через `createElement`, выводится как `<h2 />`, а разобранный из `<h2></h2>` — как `<h2></h2>`.
- Узел без документа разметку не отдает: обращение к парсеру у `null` прерывает выполнение ошибкой PHP.
- Целый документ собирают методом `Document::saveHTML`: у документа этот метод возвращает пустую строку.
- Разметку детей без самого узла возвращает [getInnerHTML](get-inner-html.md).

## Примеры

**Пример.** Код собирает разметку блока и заголовка внутри него:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$div = $document->createElement('div');
$h2 = $document->createElement('h2');
$h2->appendChild($document->createTextNode('Заказ №42'));
$div->appendChild($h2);

echo $div->getOuterHTML(), PHP_EOL;
echo $h2->getOuterHTML(), PHP_EOL;
```

Код выведет:

```text
<div><h2>Заказ №42</h2></div>
<h2>Заказ №42</h2>
```

## Смотрите также

- [Получить разметку детей Node::getInnerHTML](get-inner-html.md)
- [Document — разбор и сборка HTML](../document/index.md)
