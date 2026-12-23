---
title: Задать значение Checkbox::setValue
description: Метод Grid\Panel\Snippet\Checkbox::setValue задает значение, которое панель действий грида отправляет на сервер для отмеченного флажка.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Checkbox::setValue` задает значение флажка. Панель отправляет это значение на сервер, если пользователь отметил флажок.

Сигнатура метода в классе `Bitrix\Main\Grid\Panel\Snippet\Checkbox`:

```php
public function setValue($value = "")
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| value | `string` | Задает значение флажка. По умолчанию — пустая строка |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает тот же объект `Checkbox`, поэтому вызовы можно объединить в цепочку.

## Особенности

- Метод [toArray](to-array.md) записывает значение в ключ `VALUE`.
- Шаблон компонента `main.ui.grid` выводит значение в атрибут `value` флажка и экранирует его.
- Панель не отправляет значение неотмеченного флажка. Проверяйте на сервере, есть ли в запросе параметр с именем флажка.
- Метод не отмечает флажок. Начальное состояние задает ключ `CHECKED`. Подробнее — в разделе [Подсказка и начальное состояние](to-array.md#extra-keys).

## Примеры

**Пример.** Код задает флажку имя и значение и выводит их из описания:

```php
<?php
use Bitrix\Main\Grid\Panel\Snippet\Checkbox;
use Bitrix\Main\Grid\Panel\Snippet\Onchange;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$data =
    (new Checkbox())
        ->setName('demo_notify')
        ->setValue('Y')
        ->setOnchange(new Onchange())
        ->toArray()
;

echo $data['NAME'] . '=' . $data['VALUE'];
```

Код выведет `demo_notify=Y`.

## Смотрите также

- [Checkbox::setName](set-name.md)
- [Checkbox::toArray](to-array.md)
