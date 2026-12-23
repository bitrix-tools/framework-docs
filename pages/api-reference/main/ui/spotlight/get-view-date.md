---
title: Получить дату просмотра Spotlight::getViewDate
description: Метод Spotlight::getViewDate возвращает Unix-время просмотра подсказки пользователем или 0, если отметки нет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Spotlight::getViewDate` возвращает время, когда пользователь просмотрел подсказку.

Сигнатура метода в классе `Bitrix\Main\UI\Spotlight`:

```php
public function getViewDate($userId)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userId\* | `int` | Идентификатор пользователя |

## Возвращаемое значение

Метод возвращает Unix-время просмотра, `int`. Если отметки нет, метод возвращает `0`.

## Примеры

**Пример.** Код сохраняет отметку с заданным временем и читает ее. В блоке `finally` код удаляет отметку:

```php
<?php
use Bitrix\Main\UI\Spotlight;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$spotlight = new Spotlight('demo-documents-button');

try
{
    $spotlight->setViewDate(1, 1700000000);

    echo $spotlight->getViewDate(1);
}
finally
{
    $spotlight->unsetViewDate(1);
}
```

Код выведет `1700000000`.

## Смотрите также

- [Spotlight::setViewDate](set-view-date.md)
- [Spotlight::unsetViewDate](unset-view-date.md)
- [Spotlight::isViewed](is-viewed.md)
