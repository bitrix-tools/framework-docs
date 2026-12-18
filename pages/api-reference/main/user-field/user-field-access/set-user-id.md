---
title: Сменить пользователя UserFieldAccess::setUserId
description: Метод UserFieldAccess::setUserId записывает идентификатор пользователя в объект и возвращает этот же объект для проверки прав от другого пользователя.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserFieldAccess::setUserId` заменяет пользователя, для которого объект проверяет права. Дальнейшие вызовы проверок работают с новым значением.

Сигнатура метода в классе `Bitrix\Main\UserField\UserFieldAccess`:

```php
public function setUserId(int $userId): UserFieldAccess
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userId\* | `int` | Идентификатор пользователя, для которого объект проверяет права |

## Возвращаемое значение

Тот же объект, у которого вызвали метод. Возврат объекта позволяет собрать цепочку вызовов.

## Особенности

Метод записывает значение только в свойство `userId` и не проверяет, что пользователь существует.

## Примеры

**Пример.** Код создает объект для пользователя `1`, меняет пользователя и выводит новое значение:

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

$access = new UserFieldAccessDemo(1);
$access->setUserId(42);

echo $access->getUserId();
```

Код выведет `42`.

## Смотрите также

- [getUserId](get-user-id.md)
- [getInstance](get-instance.md)
