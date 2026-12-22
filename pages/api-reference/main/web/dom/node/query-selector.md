---
title: Найти первый узел по селектору Node::querySelector
description: Метод Node::querySelector возвращает первый узел-потомок по селектору CSS, а при отсутствии совпадений — false.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Node::querySelector` возвращает первый узел среди потомков, который подходит под селектор.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Node`:

```php
public function querySelector($queryString)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| queryString\* | `string` | Простой селектор: тег, класс, идентификатор, атрибут или вложенность через пробел |

## Возвращаемое значение

Первый найденный узел. Если совпадений нет, возвращается `false`, а не `null`: метод берет `current` от пустого списка.

## Особенности

- Метод возвращает первый подходящий узел в порядке обхода дерева.
- Поддерживаются только простые селекторы, ограничения описаны на странице [querySelectorAll](query-selector-all.md).
- Проверять результат нужно строго: `false` в нестрогом сравнении совпадает с пустым массивом и нулем.
- Сам узел не участвует в поиске, ищут только среди потомков.
- Все совпадения возвращает [querySelectorAll](query-selector-all.md).

## Примеры

**Пример.** Код находит абзац, заголовок и несуществующий класс:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$document->loadHTML('<div id="order" class="card"><h2>Заказ №42</h2><p>Принят</p></div>');

$div = $document->getElementById('order');

echo 'Первый абзац: ', $div->querySelector('p')->getNodeName(), PHP_EOL;
echo 'Заголовок по тегу: ', $div->querySelector('h2')->getTextContent(), PHP_EOL;
echo 'Нет совпадений: ', var_export($div->querySelector('.missing'), true), PHP_EOL;
```

Код выведет:

```text
Первый абзац: P
Заголовок по тегу: Заказ №42
Нет совпадений: false
```

## Смотрите также

- [Найти все узлы по селектору Node::querySelectorAll](query-selector-all.md)
- [Найти узел среди потомков Node::closest](closest.md)
