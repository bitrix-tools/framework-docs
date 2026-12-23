---
title: Проверить, доступна ли подсказка Spotlight::isAvailable
description: Метод Spotlight::isAvailable проверяет период показа, отметку о просмотре, срок жизни и тип пользователя. Возвращает true, если подсказку можно показать.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Spotlight::isAvailable` проверяет, показывать ли подсказку пользователю.

Сигнатура метода в классе `Bitrix\Main\UI\Spotlight`:

```php
public function isAvailable($userId = false)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userId | `int`, `false` | Идентификатор пользователя. По умолчанию — `false`, метод проверяет текущего пользователя |

## Возвращаемое значение

Метод возвращает `true`, если выполнены все условия. Метод возвращает `false`, если верно хотя бы одно утверждение:

- текущее время раньше даты из [setStartDate](set-start-date.md) или позже даты из [setEndDate](set-end-date.md),
- `$userId` не передан, а текущий пользователь не авторизован,
- у пользователя есть отметка о просмотре,
- с даты активации прошло больше времени, чем задано в [setLifetime](set-lifetime.md),
- пользователь не подходит под тип из [setUserType](set-user-type.md),
- тип отличается от `USER_TYPE_ALL`, а пользователь не найден или дата его регистрации не заполнена.

## Особенности

- Если подсказка еще не активирована и пользователь прошел проверки периода, авторизации и просмотра, метод сохраняет текущее время как дату активации. От нее класс отсчитывает срок жизни.
- Метод не ставит отметку о просмотре. Пока отметки нет, повторный вызов с теми же условиями возвращает `true`. Отметку сохраняет расширение `spotlight` с параметром `autoSave: true` или метод [setViewDate](set-view-date.md).

## Примеры

**Пример.** Код проверяет подсказку для пользователя с идентификатором `1` до и после отметки о просмотре. В блоке `finally` код удаляет отметку и дату активации:

```php
<?php
use Bitrix\Main\UI\Spotlight;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$spotlight = new Spotlight('demo-documents-button');
$spotlight->setUserType(Spotlight::USER_TYPE_ALL);

try
{
    var_dump($spotlight->isAvailable(1));

    $spotlight->setViewDate(1);
    var_dump($spotlight->isAvailable(1));
}
finally
{
    $spotlight->unsetViewDate(1);
    $spotlight->deactivate();
}
```

Код выведет `bool(true)` и `bool(false)`.

## Смотрите также

- [Spotlight::isViewed](is-viewed.md)
- [Spotlight::setUserType](set-user-type.md)
- [Spotlight::setLifetime](set-lifetime.md)
- [Пульсирующая подсказка spotlight](../../../../ui/spotlight.md)
