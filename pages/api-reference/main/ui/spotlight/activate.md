---
title: Активировать подсказку Spotlight::activate
description: Метод Spotlight::activate сохраняет дату активации подсказки — переданное Unix-время или текущее время.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Spotlight::activate` сохраняет дату активации подсказки. От этой даты класс отсчитывает срок жизни. По ней же он отличает давних пользователей от новых.

Сигнатура метода в классе `Bitrix\Main\UI\Spotlight`:

```php
public function activate($activationDate = false)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| activationDate | `int`, `false` | Дата активации в Unix-времени. По умолчанию — `false`, метод берет текущее время |

## Возвращаемое значение

Метод возвращает сохраненную дату — Unix-время, `int`.

## Особенности

- Метод принимает только целое число. Вместо значения другого типа, например строки `'1700000000'`, метод сохраняет текущее время.
- Повторный вызов заменяет прежнюю дату для всех пользователей.

## Примеры

**Пример.** Код активирует подсказку с заданной датой и выводит результат. В блоке `finally` код удаляет дату:

```php
<?php
use Bitrix\Main\UI\Spotlight;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$spotlight = new Spotlight('demo-documents-button');

try
{
    echo $spotlight->activate(1700000000);
}
finally
{
    $spotlight->deactivate();
}
```

Код выведет `1700000000`.

## Смотрите также

- [Spotlight::getActivationDate](get-activation-date.md)
- [Spotlight::deactivate](deactivate.md)
