---
title: Задать действия Checkbox::setOnchange
description: Метод Grid\Panel\Snippet\Checkbox::setOnchange задает объект Onchange с действиями, которые панель грида выполняет, когда пользователь отмечает флажок.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Checkbox::setOnchange` задает действия, которые панель выполняет, когда пользователь отмечает флажок. Действия передайте в объекте [Onchange](../onchange/index.md).

Вызовите метод до [toArray](to-array.md), даже если действий нет. Без этого вызова метод `toArray` завершится ошибкой.

Сигнатура метода в классе `Bitrix\Main\Grid\Panel\Snippet\Checkbox`:

```php
public function setOnchange(Snippet\Onchange $onchange)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| onchange\* | [Bitrix\Main\Grid\Panel\Snippet\Onchange](../onchange/index.md) | Задает список действий флажка |

## Возвращаемое значение

Метод возвращает тот же объект `Checkbox`, поэтому вызовы можно объединить в цепочку.

## Особенности

- Панель выполняет действия, только когда пользователь отмечает флажок.
- Если пользователь снимает отметку, панель убирает элементы, которые флажок создал действием `Actions::CREATE`. Кроме того, панель отключает все элементы, которые до этого включило действие `Actions::ACTIVATE`, даже если его выполнил другой элемент панели. Панель не отменяет другие действия.
- Метод запоминает сам объект `Onchange`, а не его массив. Метод [toArray](to-array.md) читает действия в момент вызова, поэтому действия, которые код добавил после `setOnchange`, тоже попадают в описание флажка.
- Повторный вызов заменяет объект `Onchange`.
- Метод не принимает массив действий. Для массива PHP выбрасывает `TypeError`. Передайте массив в конструктор — `new Onchange($actions)`.

## Примеры

**Пример.** Отмеченный флажок создает рядом кнопку, которая отправляет выбранные строки. Код выводит тип действия и тип элемента, который создаст панель:

```php
<?php
use Bitrix\Main\Grid\Panel\Actions;
use Bitrix\Main\Grid\Panel\Snippet;
use Bitrix\Main\Grid\Panel\Snippet\Checkbox;
use Bitrix\Main\Grid\Panel\Snippet\Onchange;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$onchange = new Onchange([
    [
        'ACTION' => Actions::CREATE,
        'DATA' => [
            (new Snippet())->getSendSelectedButton(),
        ],
    ],
]);

$checkbox =
    (new Checkbox())
        ->setId('demo_confirm_checkbox')
        ->setName('demo_confirm')
        ->setValue('Y')
        ->setText('Data is checked')
        ->setOnchange($onchange)
;

$action = $checkbox->toArray()['ONCHANGE'][0];

echo $action['ACTION'] . ' ' . $action['DATA'][0]['TYPE'];
```

Код выведет `CREATE BUTTON`.

## Смотрите также

- [Onchange::addAction](../onchange/add-action.md)
- [Checkbox::toArray](to-array.md)
