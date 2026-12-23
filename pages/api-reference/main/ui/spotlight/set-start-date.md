---
title: Задать начало периода показа Spotlight::setStartDate
description: Метод Spotlight::setStartDate задает начало периода показа подсказки в Unix-времени. Значение null снимает ограничение.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Spotlight::setStartDate` задает начало периода показа. До этой даты [isAvailable](is-available.md) возвращает `false`.

Сигнатура метода в классе `Bitrix\Main\UI\Spotlight`:

```php
public function setStartDate($startDate)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| startDate\* | `int`, `null` | Начало периода в Unix-времени. Значение `null` снимает ограничение |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Значение другого типа, например строку с датой, метод пропускает без ошибки.
- Объект не сохраняет период между запросами. Задавайте его перед каждой проверкой.

## Примеры

**Пример.** Код откладывает показ на сутки и проверяет подсказку для пользователя с идентификатором `1`:

```php
<?php
use Bitrix\Main\UI\Spotlight;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$spotlight = new Spotlight('demo-documents-button');
$spotlight->setStartDate(time() + 86400);

var_dump($spotlight->isAvailable(1));
```

Код выведет `bool(false)`.

## Смотрите также

- [Spotlight::getStartDate](get-start-date.md)
- [Spotlight::setEndDate](set-end-date.md)
- [Spotlight::isAvailable](is-available.md)
