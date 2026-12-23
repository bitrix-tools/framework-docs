---
title: Получить атрибуты контейнера колонки Layout::getContainerAttributes
description: Метод Grid\Column\UI\Layout::getContainerAttributes возвращает атрибуты HTML для контейнера колонки грида — только ширину.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Layout::getContainerAttributes` собирает атрибуты HTML для контейнера колонки. Компонент `main.ui.grid` выводит их на элементе, внутри которого находится заголовок и ручка изменения ширины.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\UI\Layout`:

```php
public function getContainerAttributes(): Attributes
```

## Возвращаемое значение

Метод возвращает новый объект [`Bitrix\Main\Html\Attributes`](../../../../html/attributes/index.md). В объекте есть только атрибут `style` со значением `width:Npx;`, если у колонки задана ширина. Если ширина не задана, объект пустой.

## Особенности

Метод записывает в контейнер только ширину. Ограничения `min-width` и `max-width` он не добавляет даже для ширины, которую задал пользователь перетаскиванием. Это сделано намеренно, чтобы ручка изменения ширины не отставала от границы колонки.

Цвет фона в атрибуты контейнера не попадает.

## Примеры

**Пример.** Код выводит атрибуты контейнера для колонки с шириной и для колонки без ширины:

```php
<?php
use Bitrix\Main\Grid\Column\Column;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$column = new Column('PRICE', ['name' => 'Цена', 'width' => 200]);
$column->setResizedByUser(true);

var_dump($column->getLayout()->getContainerAttributes()->get('style'));

$withoutWidth = new Column('NAME', ['name' => 'Название']);

var_dump($withoutWidth->getLayout()->getContainerAttributes()->get('style'));
```

Код выведет:

```text
string(12) "width:200px;"
NULL
```

## Смотрите также

- [Layout::getCellAttributes](get-cell-attributes.md)
- [Grid\Column\Column](../../column/index.md)
