---
title: Удалить дату активации Spotlight::deactivate
description: Метод Spotlight::deactivate удаляет дату активации подсказки. При следующей проверке подсказка активируется заново.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Spotlight::deactivate` удаляет дату активации подсказки.

Сигнатура метода в классе `Bitrix\Main\UI\Spotlight`:

```php
public function deactivate()
```

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод не скрывает подсказку. Следующий вызов [getActivationDate](get-activation-date.md) активирует ее заново. То же делает [isAvailable](is-available.md), если пользователь прошел проверки периода, авторизации и просмотра. Срок жизни начнется сначала.
- Отметки о просмотре остаются. Их удаляет метод [unsetViewDate](unset-view-date.md).

## Примеры

**Пример.** Код удаляет старую дату активации и показывает, что подсказка получила новую:

```php
<?php
use Bitrix\Main\UI\Spotlight;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$spotlight = new Spotlight('demo-documents-button');

try
{
    $spotlight->activate(1700000000);
    $spotlight->deactivate();

    var_dump($spotlight->getActivationDate() > 1700000000);
}
finally
{
    $spotlight->deactivate();
}
```

Код выведет `bool(true)`.

## Смотрите также

- [Spotlight::activate](activate.md)
- [Spotlight::getActivationDate](get-activation-date.md)
