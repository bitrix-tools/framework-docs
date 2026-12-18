---
title: Задать имя Button::setName
description: Метод Grid\Panel\Snippet\Button::setName задает имя кнопки панели действий грида — значение ключа NAME.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Button::setName` задает имя кнопки. Панель выводит его в атрибут HTML-элемента кнопки.

Сигнатура метода в классе `Bitrix\Main\Grid\Panel\Snippet\Button`:

```php
public function setName($name = "")
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| name | `string` | Задает имя кнопки. По умолчанию — пустая строка |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает тот же объект `Button`, поэтому вызовы можно объединить в цепочку.

## Особенности

- Метод [toArray](to-array.md) записывает имя в ключ `NAME`.
- Шаблон компонента `main.ui.grid` выводит имя в атрибут `data-name` кнопки. Если кнопку создает действие `Actions::CREATE` другого элемента панели, имя попадает в атрибут `name`.
- Готовые кнопки класса [Snippet](../index.md) имя не задают.

## Примеры

**Пример.** Код задает кнопке имя и выводит его из описания кнопки:

```php
<?php
use Bitrix\Main\Grid\Panel\Snippet\Button;
use Bitrix\Main\Grid\Panel\Snippet\Onchange;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$button =
    (new Button())
        ->setName('demo_archive')
        ->setText('Archive')
        ->setOnchange(new Onchange())
;

echo $button->toArray()['NAME'];
```

Код выведет `demo_archive`.

## Смотрите также

- [Button::setId](set-id.md)
- [Button::toArray](to-array.md)
