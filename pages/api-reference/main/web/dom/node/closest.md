---
title: Найти узел среди потомков Node::closest
description: Метод Node::closest ищет узел по селектору CSS среди потомков и возвращает первый результат или false.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Node::closest` ищет узел по селектору.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Node`:

```php
public function closest($queryString)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| queryString\* | `string` | Простой селектор: тег, класс, идентификатор, атрибут или вложенность через пробел |

## Возвращаемое значение

Первый найденный узел или `false`, если совпадений нет.

## Особенности

- Несмотря на имя, метод ищет не среди предков, а среди потомков узла: от абзаца селектор `div` не находит блок-родителя, а от блока селектор `p` находит абзац внутри.
- Поиск идет движком документа с направлением вверх, но результат совпадает с поиском среди потомков: так ведет себя движок селекторов этого класса.
- Поддерживаются только простые селекторы, ограничения описаны на странице [querySelectorAll](query-selector-all.md).
- Родителя узла возвращает метод [getParentNode](get-parent-node.md).
- Все совпадения возвращает [querySelectorAll](query-selector-all.md).

## Примеры

**Пример.** Код ищет блок от абзаца и абзац от блока:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$document->loadHTML('<div id="order" class="card"><h2>Заказ №42</h2><p>Принят</p></div>');

$div = $document->getElementById('order');
$p = $div->querySelector('p');

echo 'Блок от абзаца: ', var_export($p->closest('div'), true), PHP_EOL;
echo 'Абзац от блока: ', $div->closest('p')->getNodeName(), PHP_EOL;
echo 'Нет совпадений: ', var_export($div->closest('.missing'), true), PHP_EOL;
```

Код выведет:

```text
Блок от абзаца: false
Абзац от блока: P
Нет совпадений: false
```

## Смотрите также

- [Получить родителя Node::getParentNode](get-parent-node.md)
- [Найти первый узел по селектору Node::querySelector](query-selector.md)
