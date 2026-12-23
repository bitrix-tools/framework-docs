---
title: Проверить, просмотрена ли подсказка Spotlight::isViewed
description: Метод Spotlight::isViewed проверяет, есть ли у пользователя отметка о просмотре подсказки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Spotlight::isViewed` проверяет, есть ли у пользователя отметка о просмотре подсказки. Остальные условия показа проверяет метод [isAvailable](is-available.md).

Сигнатура метода в классе `Bitrix\Main\UI\Spotlight`:

```php
public function isViewed($userId)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userId\* | `int` | Идентификатор пользователя |

## Возвращаемое значение

Метод возвращает `true`, если отметка есть, и `false`, если ее нет.

## Примеры

**Пример.** Код ставит отметку пользователю с идентификатором `1` и проверяет ее. В блоке `finally` код удаляет отметку:

```php
<?php
use Bitrix\Main\UI\Spotlight;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$spotlight = new Spotlight('demo-documents-button');

try
{
    var_dump($spotlight->isViewed(1));

    $spotlight->setViewDate(1);
    var_dump($spotlight->isViewed(1));
}
finally
{
    $spotlight->unsetViewDate(1);
}
```

Код выведет `bool(false)` и `bool(true)`.

## Смотрите также

- [Spotlight::getViewDate](get-view-date.md)
- [Spotlight::setViewDate](set-view-date.md)
- [Spotlight::isAvailable](is-available.md)
