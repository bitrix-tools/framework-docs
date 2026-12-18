---
title: Задать подсказку Button::setTitle
description: Метод Grid\Panel\Snippet\Button::setTitle задает всплывающую подсказку кнопки панели действий грида.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Button::setTitle` задает всплывающую подсказку кнопки. Пользователь видит ее, когда наводит указатель на кнопку.

Сигнатура метода в классе `Bitrix\Main\Grid\Panel\Snippet\Button`:

```php
public function setTitle($title = "")
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| title | `string` | Задает текст подсказки. По умолчанию — пустая строка |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает тот же объект `Button`, поэтому вызовы можно объединить в цепочку.

## Особенности

- Метод [toArray](to-array.md) записывает подсказку в ключ `TITLE`.
- Шаблон компонента `main.ui.grid` выводит подсказку в атрибут `title` кнопки и экранирует ее.
- Вызов без аргумента очищает подсказку.

## Примеры

**Пример.** Код задает кнопке текст и подсказку. Затем код выводит подсказку из описания кнопки:

```php
<?php
use Bitrix\Main\Grid\Panel\Snippet\Button;
use Bitrix\Main\Grid\Panel\Snippet\Onchange;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$button =
    (new Button())
        ->setText('Archive')
        ->setTitle('Archive selected units')
        ->setOnchange(new Onchange())
;

echo $button->toArray()['TITLE'];
```

Код выведет `Archive selected units`.

## Смотрите также

- [Button::setText](set-text.md)
- [Button::toArray](to-array.md)
