---
title: Задать имя Checkbox::setName
description: Метод Grid\Panel\Snippet\Checkbox::setName задает имя флажка панели действий грида. По этому имени сервер находит значение флажка в запросе.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Checkbox::setName` задает имя флажка. По этому имени сервер находит значение отмеченного флажка в запросе панели.

Сигнатура метода в классе `Bitrix\Main\Grid\Panel\Snippet\Checkbox`:

```php
public function setName($name = "")
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| name | `string` | Задает имя флажка. По умолчанию — пустая строка |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает тот же объект `Checkbox`, поэтому вызовы можно объединить в цепочку.

## Особенности

- Метод [toArray](to-array.md) записывает имя в ключ `NAME`.
- Шаблон компонента `main.ui.grid` выводит имя в атрибут `name` флажка и экранирует его.
- Функция JavaScript `Grid.sendSelected()` отправляет значения элементов панели в параметре POST `controls`. Сервер получит значение флажка с именем `demo_notify` в `controls[demo_notify]`.
- Имя `action_all_rows_` принадлежит флажку «Для всех». Для флажка с этим именем шаблон добавляет к имени идентификатор грида и выводит стандартную подпись вместо текста из [setText](set-text.md). Метод [getForAllCheckbox](../get-for-all-checkbox.md) возвращает готовый флажок.

## Примеры

**Пример.** Код задает флажку имя и выводит его из описания флажка:

```php
<?php
use Bitrix\Main\Grid\Panel\Snippet\Checkbox;
use Bitrix\Main\Grid\Panel\Snippet\Onchange;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$checkbox =
    (new Checkbox())
        ->setName('demo_notify')
        ->setOnchange(new Onchange())
;

echo $checkbox->toArray()['NAME'];
```

Код выведет `demo_notify`.

## Смотрите также

- [Checkbox::setValue](set-value.md)
- [Checkbox::toArray](to-array.md)
