---
title: Получить дату активации Spotlight::getActivationDate
description: Метод Spotlight::getActivationDate возвращает дату активации подсказки. Если даты нет, метод активирует подсказку текущим временем.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Spotlight::getActivationDate` возвращает дату активации подсказки. Дата одна для всех пользователей.

Сигнатура метода в классе `Bitrix\Main\UI\Spotlight`:

```php
public function getActivationDate()
```

## Возвращаемое значение

Метод возвращает дату активации — Unix-время, `int`.

## Особенности

Если даты активации нет, метод активирует подсказку: сохраняет текущее время и возвращает его. С этого момента идет срок жизни подсказки.

## Примеры

**Пример.** Код задает дату активации и читает ее. В блоке `finally` код удаляет дату:

```php
<?php
use Bitrix\Main\UI\Spotlight;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$spotlight = new Spotlight('demo-documents-button');

try
{
    $spotlight->activate(1700000000);

    echo $spotlight->getActivationDate();
}
finally
{
    $spotlight->deactivate();
}
```

Код выведет `1700000000`.

## Смотрите также

- [Spotlight::activate](activate.md)
- [Spotlight::deactivate](deactivate.md)
- [Spotlight::setLifetime](set-lifetime.md)
