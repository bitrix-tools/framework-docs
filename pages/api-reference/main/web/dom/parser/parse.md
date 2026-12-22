---
title: Разобрать HTML Parser::parse
description: Абстрактный метод Parser::parse разбирает строку HTML и добавляет узлы в переданный узел. Реализация HtmlParser возвращает узел, на котором закончился разбор.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Parser::parse` разбирает строку HTML и добавляет полученные узлы в переданный узел. Метод абстрактный, поведение задает реализация `Bitrix\Main\Web\DOM\HtmlParser`.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Parser`:

```php
abstract public function parse($text = "", Node $toNode)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| text | `string` | HTML, который нужно разобрать. По умолчанию — пустая строка |
| toNode\* | `Node` | Узел, в который метод добавляет разобранные узлы |

## Возвращаемое значение

`HtmlParser` возвращает узел, на котором закончился разбор. Если разбор прервался, возвращает `null`.

## Особенности

- Параметр `text` в сигнатуре необязательный, а следующий за ним `toNode` обязательный. PHP 8 при загрузке класса выводит предупреждение `Optional parameter $text declared before required parameter $toNode is implicitly treated as a required parameter`. Оно имеет уровень `E_DEPRECATED` и на работу метода не влияет. Передавайте оба параметра.
- Узлы метод добавляет в конец дочерних узлов `toNode`. Содержимое узла метод не очищает.
- Код PHP в разметке `HtmlParser` заменяет комментариями-метками и возвращает обратно при сборке HTML. Так сохраняются вставки между тегами. Внутри `script` и `style` вместо кода останется метка, а вставка в значении атрибута попадет в дочерние узлы и испортит разметку.
- `Document::loadHTML` вызывает метод с документом: `$this->parser->parse($source, $this)`. Метод [Node::setInnerHTML](../node/set-inner-html.md) вызывает его с самим узлом.

## Примеры

**Пример.** Код разбирает HTML в документ и собирает разметку обратно:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$document->loadHTML('<div id="order"><p>Заказ №42</p></div>');

echo $document->saveHTML();
```

Код выведет `<div id="order"><p>Заказ №42</p></div>`.

## Смотрите также

- [Parser::getSource](get-source.md)
- [Document::loadHTML](../document/load-html.md)
- [Node::setInnerHTML](../node/set-inner-html.md)
