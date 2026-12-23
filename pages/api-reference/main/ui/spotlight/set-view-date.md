---
title: Сохранить отметку о просмотре Spotlight::setViewDate
description: Метод Spotlight::setViewDate сохраняет отметку о просмотре подсказки для пользователя — переданное Unix-время или текущее время.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Spotlight::setViewDate` сохраняет отметку о просмотре подсказки. После этого [isAvailable](is-available.md) возвращает для пользователя `false`.

Сигнатура метода в классе `Bitrix\Main\UI\Spotlight`:

```php
public function setViewDate($userId, $date = false)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userId\* | `int` | Идентификатор пользователя |
| date | `int`, `false` | Время просмотра в Unix-времени. По умолчанию — `false`, метод берет текущее время |

## Возвращаемое значение

Метод возвращает сохраненное время — Unix-время, `int`.

## Особенности

- Метод принимает в `$date` только целое число. Вместо значения другого типа метод сохраняет текущее время.
- Значение `0` не считается отметкой: метод [isViewed](is-viewed.md) вернет `false`.

## Примеры

**Пример.** Код сохраняет отметку пользователю с идентификатором `1`. В блоке `finally` код удаляет отметку:

```php
<?php
use Bitrix\Main\UI\Spotlight;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$spotlight = new Spotlight('demo-documents-button');

try
{
    echo $spotlight->setViewDate(1, 1700000000);
}
finally
{
    $spotlight->unsetViewDate(1);
}
```

Код выведет `1700000000`.

## Смотрите также

- [Spotlight::getViewDate](get-view-date.md)
- [Spotlight::unsetViewDate](unset-view-date.md)
- [Spotlight::isViewed](is-viewed.md)
