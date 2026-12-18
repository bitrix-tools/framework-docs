---
title: Получить пользователя UserFieldAccess::getUserId
description: Метод UserFieldAccess::getUserId возвращает идентификатор пользователя, для которого объект проверяет права на пользовательские поля.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserFieldAccess::getUserId` возвращает идентификатор пользователя, для которого объект проверяет права. Значение задает конструктор или метод [setUserId](set-user-id.md).

Сигнатура метода в классе `Bitrix\Main\UserField\UserFieldAccess`:

```php
public function getUserId(): int
```

## Возвращаемое значение

Значение свойства `userId`. Если конструктор не получил пользователя, значение определяет метод по умолчанию. Он возвращает идентификатор текущего пользователя, когда глобальный `$USER` — объект `CUser`, и `0` в остальных случаях.

## Особенности

В командной строке и в фоновых задачах глобальный `$USER` обычно не является объектом `CUser`, поэтому объект без параметров работает с пользователем `0`.

Текущего пользователя метод по умолчанию берет через `CurrentUser::get()->getId()`, а не из свойства глобального объекта.

## Примеры

**Пример.** Код создает два объекта, без пользователя и с пользователем, и выводит значения:

```php
<?php
use Bitrix\Main\UserField\UserFieldAccess;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class UserFieldAccessDemo extends UserFieldAccess
{
    protected function getAvailableEntityIds(): array
    {
        return ['USER'];
    }
}

echo (new UserFieldAccessDemo())->getUserId() . PHP_EOL;
echo (new UserFieldAccessDemo(7))->getUserId();
```

Код выведет:

```text
0
7
```

## Смотрите также

- [setUserId](set-user-id.md)
- [getInstance](get-instance.md)
