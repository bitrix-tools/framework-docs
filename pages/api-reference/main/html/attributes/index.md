---
title: Attributes — набор HTML-атрибутов
description: Класс Bitrix\Main\Html\Attributes хранит атрибуты HTML-элемента и выводит их строкой с экранированием имен и значений.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Html`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Attributes` собирает атрибуты HTML-элемента и выводит их готовой строкой. К нему приходят, когда компонент или свой код формирует разметку и нужно экранировать имена и значения атрибутов.

Объект создают конструктором без аргументов. Атрибуты задают методами [set](set.md) и [setData](set-data.md), значения читают методом [get](get.md), атрибуты убирают методом [remove](remove.md). Методы задания возвращают тот же объект, поэтому вызовы объединяют в цепочку.

Готовый набор атрибутов возвращают методы [Layout::getCellAttributes](../../grid/column/ui/layout/get-cell-attributes.md) и [Layout::getContainerAttributes](../../grid/column/ui/layout/get-container-attributes.md). Компонент `main.ui.grid` выводит строку атрибутов на элементе `th` и отдельно забирает значение `class` методом `remove`.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [set](set.md) | Задает атрибут по имени | |
| [setData](set-data.md) | Задает атрибут `data-*` по имени без префикса | |
| [get](get.md) | Возвращает значение атрибута | |
| [remove](remove.md) | Удаляет атрибут и возвращает его значение | |

## Вывод в HTML {#html-output}

Объект приводят к строке явно, через `(string)`, или в конкатенации. Строку собирает магический метод `__toString`, он обходит атрибуты в порядке добавления.

Правила сборки строки.

- Пустой набор дает пустую строку.
- Строка начинается и заканчивается пробелом.
- Атрибут со значением `null` в строку не попадает.
- Имя и значение метод экранирует через `HtmlFilter::encode`, поэтому кавычки и угловые скобки разметку не ломают.
- Значение атрибута `data-*`, которое является массивом, выводится как JSON в круглых скобках. Логическое значение такого атрибута выводится как `true` или `false`.
- Значение остальных атрибутов приводится к строке.

Атрибут со значением `null` остается в наборе. Метод [get](get.md) возвращает для него `null`, как и для незаданного атрибута.

## Особенности

- Класс не проверяет имена и значения атрибутов, он сохраняет их как есть. Экранирование выполняет метод `__toString` при выводе.
- Атрибуты выводятся без пробела между ними. Строку из нескольких атрибутов не разбирают на части, значения читают методом [get](get.md).
- Повторный вызов с тем же именем заменяет значение атрибута.

## Примеры

**Пример.** Код собирает три атрибута, читает их значения и отдельно выводит строку объекта с одним атрибутом:

```php
<?php
use Bitrix\Main\Html\Attributes;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$attributes = (new Attributes())
    ->set('class', 'demo-cell')
    ->set('id', 'demo-price')
    ->setData('entity', ['id' => 5]);

var_dump($attributes->get('class'));
var_dump($attributes->get('id'));
var_dump($attributes->get('data-entity'));

$single = (new Attributes())->set('id', 'demo-price');
var_dump((string)$single);
```

Код выведет:

```text
string(9) "demo-cell"
string(10) "demo-price"
array(1) {
  ["id"]=>
  int(5)
}
string(17) " id="demo-price" "
```

## Смотрите также

- [Layout::getCellAttributes](../../grid/column/ui/layout/get-cell-attributes.md)
- [Layout::getContainerAttributes](../../grid/column/ui/layout/get-container-attributes.md)
