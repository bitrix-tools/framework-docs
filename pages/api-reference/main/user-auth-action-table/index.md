---
title: UserAuthActionTable — ORM-класс отложенных действий с сессиями пользователей
description: Класс Bitrix\Main\UserAuthActionTable хранит действия, которые ядро выполняет с сессиями пользователя на следующем хите, — выход из системы и обновление данных пользователя в сессии.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `UserAuthActionTable` — ORM-класс отложенных действий с сессиями пользователей. Одна запись — одно действие для всех сессий одного пользователя. Действие `logout` завершает сессии пользователя, действие `update` заново загружает в сессию данные пользователя и его группы.

Ядро само добавляет действия, когда меняются данные, от которых зависит сессия:

- метод `CUser::Update` добавляет `logout`, если пользователя деактивировали или сменили пароль пользователю без внешней авторизации. Если в третьем аргументе `authActions` передать `false`, метод не добавляет действие,
- метод `CUser::SetUserGroup` добавляет `update`, если группы пользователя изменились,
- метод `CUser::Delete` добавляет `logout` для удаленного пользователя,
- метод `delete` класса [ApplicationPasswordTable](../authentication/application-password-table/index.md) добавляет `logout` для сессий, открытых по удаленному паролю приложения.

Методы [addLogoutAction](add-logout-action.md) и [addUpdateAction](add-update-action.md) вызывайте в своем коде, например чтобы завершить сессии пользователя после изменения прав в своем модуле или обновить сессию после того, как код изменил группы в обход `CUser`. Методы `getList`, `query` и другие методы выборки [DataManager](../orm/data/data-manager/index.md) читают действия.

## Как ядро выполняет действия {#processing}

Метод `CUser::CheckAuthActions` проверяет действия на каждом хите авторизованного пользователя. Метод выбирает действия пользователя по возрастанию `PRIORITY`, а при равном приоритете — от новых к старым. Затем метод пропускает действия:

- которые уже выполнил в этой сессии — метод хранит их номера в сессии,
- у которых заполнено поле `APPLICATION_ID`, если сессию открыли не по паролю этого приложения,
- у которых дата `ACTION_DATE` еще не наступила.

Метод отмечает первое подходящее действие в сессии выполненным и выполняет его:

- `logout` — метод вызывает `CUser::Logout`. Если пользователь сам сменил себе пароль, ядро не завершает текущую сессию, а остальные сессии пользователя завершает,
- `update` — метод вызывает `CUser::UpdateSessionData` и загружает в сессию логин, имя, адрес электронной почты, группы и другие данные пользователя.

За один хит метод выполняет не больше одного действия. Остальные подходящие действия он выполнит на следующих хитах.

Если пользователь вошел на этом хите, метод отмечает действия выполненными и не выполняет их. Сессия и так содержит свежие данные.

Агент `CUser::AuthActionsCleanUpAgent` раз в сутки удаляет действия, дата которых прошла больше суток назад.

## Константы {#constants}

| Константа | Значение | Описание |
| --- | --- | --- |
| `ACTION_LOGOUT` | `'logout'` | Действие — завершить сессии пользователя |
| `ACTION_UPDATE` | `'update'` | Действие — обновить данные пользователя в сессии |
| `PRIORITY_HIGH` | `100` | Приоритет действия `logout`. Метод `CUser::CheckAuthActions` проверяет такие действия первыми |
| `PRIORITY_LOW` | `200` | Приоритет действия `update` |

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [addLogoutAction](add-logout-action.md) | Добавляет действие, которое завершит сессии пользователя на следующем хите | |
| [addUpdateAction](add-update-action.md) | Добавляет действие, которое обновит данные пользователя в его сессиях | |

## Поля {#fields}

| Поле | Тип | Описание |
| --- | --- | --- |
| `ID` | `IntegerField` | Идентификатор действия. Первичный ключ, ORM заполняет поле при добавлении |
| `USER_ID` | `IntegerField` | Идентификатор пользователя, сессии которого затрагивает действие |
| `PRIORITY` | `IntegerField` | Приоритет действия — константа `PRIORITY_HIGH` или `PRIORITY_LOW`. Чем меньше число, тем раньше метод `CUser::CheckAuthActions` проверяет действие |
| `ACTION` | `StringField` | Действие — константа `ACTION_LOGOUT` или `ACTION_UPDATE` |
| `ACTION_DATE` | `DatetimeField` | Дата, начиная с которой ядро выполняет действие |
| `APPLICATION_ID` | `StringField` | Идентификатор приложения из поля `APPLICATION_ID` класса [ApplicationPasswordTable](../authentication/application-password-table/index.md). Если поле заполнено, действие затрагивает только сессии, открытые по паролю этого приложения |

Карта полей не отмечает поля обязательными и не объявляет связей с другими ORM-классами.

**Пример.** Для примера код создает временного пользователя внутри транзакции и добавляет ему действие `logout`. Затем код читает действия `logout` пользователя. В конце код откатывает транзакцию, и пользователь вместе с действием пропадает:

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

    UserAuthActionTable::addLogoutAction($userId);

    $actions =
        UserAuthActionTable::query()
            ->setSelect(['ACTION', 'PRIORITY'])
            ->where('USER_ID', $userId)
            ->where('ACTION', UserAuthActionTable::ACTION_LOGOUT)
            ->fetchAll()
    ;

    foreach ($actions as $action)
    {
        echo $action['ACTION'] . ' ' . $action['PRIORITY'];
    }
}
finally
{
    $connection->rollbackTransaction();
}
```

Код выведет `logout 100`.

## Наследование {#inheritance}

Класс наследует [Bitrix\Main\ORM\Data\DataManager](../orm/data/data-manager/index.md).

### Методы трейтов {#trait-methods}

| Метод | Трейт | Описание |
| --- | --- | --- |
| [deleteByFilter](../orm/data/internal/delete-by-filter-trait/delete-by-filter.md) | [DeleteByFilterTrait](../orm/data/internal/delete-by-filter-trait/index.md) | Удаляет действия, которые подходят под фильтр, одним запросом `DELETE`. Так агент `CUser::AuthActionsCleanUpAgent` удаляет старые действия |

### Унаследованные методы {#inherited-methods}

Методы выборки `getList`, `getByPrimary`, `getRow`, `getCount`, `query` и методы записи `add`, `update`, `delete` работают как в классе [DataManager](../orm/data/data-manager/index.md).

## Смотрите также

- [ApplicationPasswordTable](../authentication/application-password-table/index.md)
- [UserTable](../user-table/index.md)
- [UserGroupTable](../user-group-table/index.md)
