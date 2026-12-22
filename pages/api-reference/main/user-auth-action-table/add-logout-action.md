---
title: Добавить действие выхода из системы UserAuthActionTable::addLogoutAction
description: Метод UserAuthActionTable::addLogoutAction добавляет действие logout — на следующем хите ядро завершит сессии пользователя или только сессии, открытые по паролю приложения.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserAuthActionTable::addLogoutAction` добавляет действие `logout` с приоритетом `PRIORITY_HIGH` и текущей датой. Метод `CUser::CheckAuthActions` находит действие на следующем хите в каждой сессии пользователя и завершает эту сессию.

Метод `CUser::Delete` и метод `delete` класса [ApplicationPasswordTable](../authentication/application-password-table/index.md) вызывают `addLogoutAction` сами. Метод `CUser::Update` добавляет такое же действие, когда пользователя деактивируют или меняют пароль пользователю без внешней авторизации.

Сигнатура метода в классе `Bitrix\Main\UserAuthActionTable`:

```php
public static function addLogoutAction($userId, $applicationId = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userId\* | `int` | Задает идентификатор пользователя |
| applicationId | `string` \| `null` | Задает идентификатор приложения из поля `APPLICATION_ID` класса [ApplicationPasswordTable](../authentication/application-password-table/index.md). Тогда ядро завершает только сессии, открытые по паролю этого приложения. По умолчанию — `null`. Тогда ядро завершает все сессии пользователя |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает объект [AddResult](../orm/data/add-result/index.md) — результат метода [add](../orm/data/data-manager/add.md). Метод [getId](../orm/data/add-result/get-id.md) возвращает идентификатор добавленного действия.

## Особенности

- Метод не проверяет, что пользователь существует, и не завершает сессии сразу. Ядро завершает сессии на следующем хите пользователя. Подробнее — в разделе [Как ядро выполняет действия](index.md#processing).
- Если пользователь сам сменил себе пароль методом `CUser::Update`, ядро не завершает текущую сессию. Ядро отмечает это в сессии, и метод `CUser::CheckAuthActions` один раз пропускает действие `logout`.
- Агент `CUser::AuthActionsCleanUpAgent` удаляет действие, когда с его даты пройдет больше суток. Если пользователь за это время не открывал сайт в какой-то сессии, эта сессия не завершится по действию.

## Примеры

**Пример.** Для примера код создает временного пользователя внутри транзакции и добавляет ему действие `logout`. В конце код откатывает транзакцию, и пользователь вместе с действием пропадает:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Security\Random;
use Bitrix\Main\UserAuthActionTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$connection = Application::getConnection();
$connection->startTransaction();

try
{
    $suffix = Random::getString(8);
    $password = Random::getString(12, true) . 'aA1!';

    $user = new CUser();
    $userId = (int)$user->Add([
        'LOGIN' => 'demo_api_' . $suffix,
        'EMAIL' => 'demo_api_' . $suffix . '@example.ru',
        'PASSWORD' => $password,
        'CONFIRM_PASSWORD' => $password,
    ]);

    if ($userId <= 0)
    {
        echo $user->LAST_ERROR;
        return;
    }

    $result = UserAuthActionTable::addLogoutAction($userId);

    $action = UserAuthActionTable::getRowById($result->getId());

    echo $action['ACTION'] . ' ' . $action['PRIORITY'] . ' ' . var_export($action['APPLICATION_ID'], true);
}
finally
{
    $connection->rollbackTransaction();
}
```

Код выведет `logout 100 NULL`.

Поле `APPLICATION_ID` пустое, поэтому действие затрагивает все сессии пользователя.

## Смотрите также

- [UserAuthActionTable::addUpdateAction](add-update-action.md)
- [ApplicationPasswordTable](../authentication/application-password-table/index.md)
