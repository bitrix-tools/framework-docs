---
title: Задать конец периода показа Spotlight::setEndDate
description: Метод Spotlight::setEndDate задает конец периода показа подсказки в Unix-времени. Значение 0 снимает ограничение.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Spotlight::setEndDate` задает конец периода показа. После этой даты [isAvailable](is-available.md) возвращает `false`.

Сигнатура метода в классе `Bitrix\Main\UI\Spotlight`:

```php
public function setEndDate($endDate)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| endDate\* | `int` | Конец периода в Unix-времени. Значение `0` снимает ограничение |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Значение `null` метод пропускает, и остается прежняя дата. Чтобы снять ограничение, передайте `0`.
- Передавайте только целое число. Метод сохраняет и непустую строку, но проверка периода рассчитана на Unix-время.
- Объект не сохраняет период между запросами. Задавайте его перед каждой проверкой.

## Примеры

**Пример.** Код задает конец периода, пробует снять его значением `null`, а затем снимает значением `0`:

```php
<?php
use Bitrix\Main\UI\Spotlight;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$spotlight = new Spotlight('demo-documents-button');
$spotlight->setEndDate(1700000000);

$spotlight->setEndDate(null);
var_dump($spotlight->getEndDate());

$spotlight->setEndDate(0);
var_dump($spotlight->getEndDate());
```

Код выведет `int(1700000000)` и `int(0)`.

## Смотрите также

- [Spotlight::getEndDate](get-end-date.md)
- [Spotlight::setStartDate](set-start-date.md)
- [Spotlight::setLifetime](set-lifetime.md)
