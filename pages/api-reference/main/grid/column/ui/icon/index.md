---
title: Grid\Column\UI\Icon — иконка заголовка колонки
description: Класс Bitrix\Main\Grid\Column\UI\Icon хранит адрес картинки и текст подсказки для иконки перед названием колонки грида.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Grid\Column\UI`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Icon` хранит иконку, которую грид выводит перед названием колонки в заголовке. Объект создают, когда колонке нужна картинка, а рядом с ней текст подсказки.

В грид иконка попадает двумя способами. Первый — передать объект в метод `setIcon`. Метод объявлен в трейте `Bitrix\Main\Grid\Column\UI\ColumnFields`, строка таблицы «Вид колонки» есть на странице [Grid\Column\Column](../../column/index.md#view). Второй способ — задать адрес в ключе `iconUrl` массива параметров [конструктора колонки](../../column/construct.md), подпись — в ключе `iconTitle`. Конструктор создает объект, только если ключ `iconUrl` задан.

Компонент `main.ui.grid` читает объект методами `getUrl` и `getTitle` и переносит значения в ключи заголовка `iconUrl` и `iconTitle`. Шаблон компонента выводит картинку, только если адрес не пустой, и экранирует адрес и подпись. Подпись попадает и в атрибут `title`, и в атрибут `alt` картинки.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает иконку с адресом картинки и подписью | |
| [setUrl](set-url.md) | Задает адрес картинки | |
| [getUrl](get-url.md) | Возвращает адрес картинки | |
| [setTitle](set-title.md) | Задает подпись иконки | |
| [getTitle](get-title.md) | Возвращает подпись иконки | |

## Особенности

- Методы `setUrl` и `setTitle` возвращают тот же объект, поэтому вызовы объединяют в цепочку.
- Класс не проверяет формат картинки, ее размер, схему адреса и допустимость относительного пути. Класс также не проверяет длину подписи.
- Подпись можно убрать, передав в метод `setTitle` значение `null`. Тогда шаблон компонента выводит у картинки пустые атрибуты `title` и `alt`.
- Пустая строка в методе `setUrl` оставляет иконку без картинки. Картинку не выводит шаблон компонента, а не класс. Класс возвращает адрес как есть.

## Примеры

**Пример.** Код задает иконку колонки ключами конструктора, затем заменяет ее объектом:

```php
<?php
use Bitrix\Main\Grid\Column\Column;
use Bitrix\Main\Grid\Column\UI\Icon;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$column = new Column('PRICE', [
    'name' => 'Цена',
    'iconUrl' => '/upload/demo/price.svg',
    'iconTitle' => 'Цена',
]);

var_dump($column->getIcon()->getUrl());
var_dump($column->getIcon()->getTitle());

$column->setIcon(new Icon('/upload/demo/sum.svg', 'Сумма'));

var_dump($column->getIcon()->getUrl());
var_dump($column->getIcon()->getTitle());
```

Код выведет:

```text
string(22) "/upload/demo/price.svg"
string(8) "Цена"
string(20) "/upload/demo/sum.svg"
string(10) "Сумма"
```

## Смотрите также

- [Grid\Column\UI\Hint](../hint/index.md)
- [Grid\Column\UI\Layout](../layout/index.md)
- [Grid\Column\Column](../../column/index.md)
