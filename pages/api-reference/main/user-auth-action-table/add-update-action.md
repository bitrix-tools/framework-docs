---
title: Добавить действие обновления сессии UserAuthActionTable::addUpdateAction
description: Метод UserAuthActionTable::addUpdateAction добавляет действие update — с указанной даты ядро заново загружает данные и группы пользователя в его сессии.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserAuthActionTable::addUpdateAction` добавляет действие `update` с приоритетом `PRIORITY_LOW`. Начиная с даты действия метод `CUser::CheckAuthActions` на следующем хите в каждой сессии пользователя вызывает `CUser::UpdateSessionData`. Метод `CUser::UpdateSessionData` заново загружает в сессию логин, имя, адрес электронной почты, группы и другие данные пользователя.

Метод `CUser::SetUserGroup` вызывает `addUpdateAction` сам, если группы пользователя изменились. Для каждой будущей даты начала или окончания членства в группе `CUser::SetUserGroup` добавляет отдельное действие с этой датой.

Сигнатура метода в классе `Bitrix\Main\UserAuthActionTable`:

```php
public static function addUpdateAction($userId, ?Type\DateTime $date = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userId\* | `int` | Задает идентификатор пользователя. Сигнатура PHP не объявляет тип |
| date | [Bitrix\Main\Type\DateTime](../type/date-time/index.md) \| `null` | Задает дату, начиная с которой ядро обновляет сессии. По умолчанию — `null`. Тогда метод берет текущую дату |

## Возвращаемое значение

Метод возвращает объект [AddResult](../orm/data/add-result/index.md) — результат метода [add](../orm/data/data-manager/add.md). Метод [getId](../orm/data/add-result/get-id.md) возвращает идентификатор добавленного действия.

## Особенности

- Метод не проверяет, что пользователь существует, и не обновляет сессии сразу. Порядок выполнения — в разделе [Как ядро выполняет действия](index.md#processing).
- Ядро пропускает действие с датой в будущем, пока дата не наступит. Так ядро обновляет сессию, когда членство пользователя в группе начинается или заканчивается.
- Метод `CUser::CheckAuthActions` проверяет действие `update` после действий `logout`, у которых приоритет выше.

## Примеры

**Пример.** Для примера код создает временного пользователя внутри транзакции и добавляет ему действие `update` на завтра. В конце код откатывает транзакцию, и пользователь вместе с действием пропадает:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Security\Random;
use Bitrix\Main\Type\DateTime;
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

    $date = (new DateTime())->add('1 day');

    $result = UserAuthActionTable::addUpdateAction($userId, $date);

    $action = UserAuthActionTable::getRowById($result->getId());

    echo $action['ACTION'] . ' ' . $action['PRIORITY'] . ' ';
    echo $action['ACTION_DATE']->getTimestamp() > time() ? 'later' : 'now';
}
finally
{
    $connection->rollbackTransaction();
}
```

Код выведет `update 200 later`.

Дата действия еще не наступила, поэтому ядро обновит сессии пользователя только завтра.

## Смотрите также

- [UserAuthActionTable::addLogoutAction](add-logout-action.md)
- [UserGroupTable](../user-group-table/index.md)
- [UserTable::getUserGroupIds](../user-table/get-user-group-ids.md)
