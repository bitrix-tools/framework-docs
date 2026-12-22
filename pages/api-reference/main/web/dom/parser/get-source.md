---
title: Собрать HTML узла Parser::getSource
description: Абстрактный метод Parser::getSource возвращает HTML переданного узла. Реализация HtmlParser собирает разметку по типу узла.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Parser::getSource` собирает HTML переданного узла. Метод абстрактный, поведение задает реализация `Bitrix\Main\Web\DOM\HtmlParser`.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Parser`:

```php
abstract public function getSource(Node $node)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| node\* | `Node` | Узел, разметку которого метод собирает |

## Возвращаемое значение

`HtmlParser` возвращает строку HTML. Вид строки зависит от типа узла.

| Тип узла | Что возвращает метод |
| --- | --- |
| Элемент | Имя тега строчными буквами, атрибуты и дочерние узлы. Без дочерних узлов — самозакрывающийся тег, например `<br />` |
| Атрибут | Пару `имя="значение"` |
| Текстовый узел | Текст с экранированием. Внутри тегов `SCRIPT` и `STYLE` текст возвращается без экранирования |
| Комментарий | `<!--` и `-->` вокруг значения. Вставки PHP метод возвращает на место |
| Тип документа | `<!DOCTYPE html>` |

Для остальных типов узлов метод возвращает пустую строку.

## Особенности

- Метод экранирует значения атрибутов и текст через `HtmlFilter`. Это сохраняет структуру разметки, но не очищает ее от скриптов: содержимое `script`, обработчики вида `onclick` и ссылки `javascript:` остаются. HTML из недоверенного источника очищайте отдельно.
- Метод возвращает разметку одного узла вместе с его тегом. Разметку дочерних узлов без тега возвращает [Node::getInnerHTML](../node/get-inner-html.md).
- Метод вызывается из [Node::getOuterHTML](../node/get-outer-html.md) и [Node::getInnerHTML](../node/get-inner-html.md).

## Примеры

**Пример.** Код собирает разметку узла по идентификатору:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$document->loadHTML('<div id="order"><p>Заказ №42</p></div>');

$node = $document->getElementById('order');

echo $document->getParser()->getSource($node);
```

Код выведет `<div id="order"><p>Заказ №42</p></div>`.

## Смотрите также

- [Parser::parse](parse.md)
- [Node::getOuterHTML](../node/get-outer-html.md)
- [Node::getInnerHTML](../node/get-inner-html.md)
