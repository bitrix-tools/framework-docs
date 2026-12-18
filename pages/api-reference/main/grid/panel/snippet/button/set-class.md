---
title: Задать CSS-класс Button::setClass
description: Метод Grid\Panel\Snippet\Button::setClass задает CSS-класс кнопки панели действий грида, например ui-btn-primary.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Button::setClass` задает CSS-класс кнопки. CSS-класс меняет вид кнопки, например цвет или значок.

Сигнатура метода в классе `Bitrix\Main\Grid\Panel\Snippet\Button`:

```php
public function setClass($class = "")
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| class | `string` | Задает один или несколько CSS-классов через пробел. По умолчанию — пустая строка |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает тот же объект `Button`, поэтому вызовы можно объединить в цепочку.

## Особенности

- Метод [toArray](to-array.md) записывает класс в ключ `CLASS`.
- Шаблон компонента `main.ui.grid` выводит кнопку с классом `ui-btn` и переданным классом. Если класс пустой, шаблон добавляет класс `ui-btn-light-border`.
- Если кнопку создает действие `Actions::CREATE` другого элемента панели, кнопка получает класс `ui-btn` и переданный класс, без класса по умолчанию.
- Готовые кнопки класса [Snippet](../index.md) используют классы из констант `Bitrix\Main\Grid\Panel\DefaultValue`, например `ui-btn-success` у кнопки «Сохранить» и `ui-btn-link ui-btn-icon-cancel` у кнопки «Удалить».

## Примеры

**Пример.** Код задает кнопке класс основной кнопки и выводит его:

```php
<?php
use Bitrix\Main\Grid\Panel\Snippet\Button;
use Bitrix\Main\Grid\Panel\Snippet\Onchange;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$button =
    (new Button())
        ->setClass('ui-btn-primary')
        ->setText('Archive')
        ->setOnchange(new Onchange())
;

echo $button->toArray()['CLASS'];
```

Код выведет `ui-btn-primary`.

## Смотрите также

- [Button::setText](set-text.md)
- [Button::toArray](to-array.md)
