---
title: Создать участника по коду доступа DataProvider::getEntity
description: Метод DataProvider::getEntity создает участника интерфейса настройки прав по типу и идентификатору из кода доступа. Для неизвестного типа метод выбрасывает исключение UnknownEntityTypeException.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `DataProvider::getEntity` создает объект участника интерфейса настройки прав — пользователя, группы, отдела или объединения. Метод принимает тип и идентификатор в том виде, в каком их возвращает класс [AccessCode](../../../access/access-code/index.md) после разбора кода доступа.

Сигнатура метода в классе `Bitrix\Main\UI\AccessRights\DataProvider`:

```php
public function getEntity(string $type, int $id): Entity\AccessRightEntityInterface
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| type\* | `string` | Задает тип участника — результат метода [AccessCode::getEntityType](../../../access/access-code/get-entity-type.md), например `users` или `groups`. Допустимые типы — в разделе [Какие типы поддерживает провайдер](index.md#types) |
| id\* | `int` | Задает идентификатор участника — результат метода [AccessCode::getEntityId](../../../access/access-code/get-entity-id.md) |

## Возвращаемое значение

Метод возвращает новый объект с интерфейсом [AccessRightEntityInterface](../entity/access-right-entity-interface/index.md). Класс объекта зависит от типа, например `Bitrix\Main\UI\AccessRights\Entity\User` для типа `users`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\UI\AccessRights\Exception\UnknownEntityTypeException` | Код передал тип, которого нет в списке метода, например `chat` или `users_all`. Для типа `sonetgroups` — если не установлен модуль `socialnetwork`. У исключения пустое сообщение, класс исключения наследует `Bitrix\Main\SystemException` |

## Особенности

- Метод создает объект конструктором класса участника, и конструктор сразу загружает данные участника. Чтобы проверить, есть ли участник, вызовите метод [exists](../entity/access-right-entity-interface/exists.md).
- Метод не проверяет, есть ли у текущего пользователя право видеть участника.
- Класс `Department` для типа `departments` читает структуру методом `CIntranetUtils::GetStructure` и не подключает модуль `intranet` сам. Метод `getEntity` тоже не подключает модуль. Если класс `CIntranetUtils` к этому моменту не загружен, PHP останавливает выполнение с ошибкой `Error`. Перед вызовом с типом `departments` подключите модуль методом `Loader::includeModule('intranet')`. На сайте без модуля `intranet` не передавайте этот тип.
- Если нужны данные многих пользователей, сначала загрузите их одним запросом статическим методом `User::preLoadModels` с фильтром по идентификаторам. Без этого вызова каждый объект `User` выполнит свой запрос к базе данных.

## Примеры

**Пример.** Код создает временную группу `demo_api_group`, собирает данные участников по списку кодов доступа и не включает в список коды неизвестного типа и участников, которых нет. Так модули готовят список участников роли для интерфейса настройки прав. Блок `finally` удаляет группу:

```php
<?php
use Bitrix\Main\Access\AccessCode;
use Bitrix\Main\UI\AccessRights\DataProvider;
use Bitrix\Main\UI\AccessRights\Exception\UnknownEntityTypeException;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$groupId = (int)(new CGroup())->Add([
    'NAME' => 'demo_api_group',
    'ACTIVE' => 'Y',
]);

try
{
    $provider = new DataProvider();
    $members = [];

    foreach (['G' . $groupId, 'AE', 'G999999999', 'CHAT5'] as $code)
    {
        $accessCode = new AccessCode($code);

        try
        {
            $entity = $provider->getEntity($accessCode->getEntityType(), $accessCode->getEntityId());
        }
        catch (UnknownEntityTypeException $exception)
        {
            continue;
        }

        if (!$entity->exists())
        {
            continue;
        }

        $members[] = $entity->getType() . ': ' . $entity->getName();
    }

    echo implode(PHP_EOL, $members);
}
finally
{
    if ($groupId > 0)
    {
        CGroup::Delete($groupId);
    }
}
```

Код выведет:

```text
groups: demo_api_group
users: Всем сотрудникам
```

Группы `G999999999` на сайте нет, а провайдер не поддерживает тип `chat` у кода `CHAT5`. Название объединения «Всем сотрудникам» зависит от языка сайта.

## Смотрите также

- [AccessRightEntityInterface::getMetaData](../entity/access-right-entity-interface/get-meta-data.md)
- [AccessCode](../../../access/access-code/index.md)
