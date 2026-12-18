---
title: Задать действия Button::setOnchange
description: Метод Grid\Panel\Snippet\Button::setOnchange задает объект Onchange с действиями, которые кнопка панели грида выполняет при нажатии.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Button::setOnchange` задает действия, которые панель выполняет, когда пользователь нажимает кнопку. Действия передайте в объекте [Onchange](../onchange/index.md).

Вызовите метод до [toArray](to-array.md). Без этого вызова метод `toArray` завершится ошибкой.

Сигнатура метода в классе `Bitrix\Main\Grid\Panel\Snippet\Button`:

```php
public function setOnchange(Snippet\Onchange $onchange)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| onchange\* | `Bitrix\Main\Grid\Panel\Snippet\Onchange` | Задает список действий кнопки |

## Возвращаемое значение

Метод возвращает тот же объект `Button`, поэтому вызовы можно объединить в цепочку.

## Особенности

- Метод запоминает сам объект `Onchange`, а не его массив. Метод [toArray](to-array.md) читает действия в момент вызова, поэтому действия, которые код добавил после `setOnchange`, тоже попадают в кнопку.
- Повторный вызов заменяет объект `Onchange`.
- Метод не принимает массив действий. Сигнатура объявляет параметр с типом `Onchange`, поэтому для массива PHP выбрасывает `TypeError`. Передайте массив в конструктор — `new Onchange($actions)`.
- Если в объекте `Onchange` нет действий, ключ `ONCHANGE` в описании кнопки равен `null`.

## Примеры

**Пример.** Код передает кнопке пустой объект `Onchange` и добавляет действие уже после `setOnchange`. Действие попадает в описание кнопки:

```php
<?php
use Bitrix\Main\Grid\Panel\Actions;
use Bitrix\Main\Grid\Panel\Snippet\Button;
use Bitrix\Main\Grid\Panel\Snippet\Onchange;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$onchange = new Onchange();

$button =
    (new Button())
        ->setText('Archive')
        ->setOnchange($onchange)
;

$onchange->addAction([
    'ACTION' => Actions::CALLBACK,
    'DATA' => [
        ['JS' => 'BX.Demo.archiveSelected()'],
    ],
]);

echo $button->toArray()['ONCHANGE'][0]['DATA'][0]['JS'];
```

Код выведет `BX.Demo.archiveSelected()`.

## Смотрите также

- [Onchange::addAction](../onchange/add-action.md)
- [Button::toArray](to-array.md)
