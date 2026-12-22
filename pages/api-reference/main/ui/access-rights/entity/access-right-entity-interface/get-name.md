---
title: Получить название участника AccessRightEntityInterface::getName
description: Метод AccessRightEntityInterface::getName возвращает название участника интерфейса настройки прав — имя пользователя, название группы, отдела или объединения вроде «Всем сотрудникам».
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AccessRightEntityInterface::getName` возвращает название участника, которое интерфейс настройки прав показывает в списке участников роли.

Сигнатура метода в интерфейсе `Bitrix\Main\UI\AccessRights\Entity\AccessRightEntityInterface`:

```php
public function getName(): string;
```

## Возвращаемое значение

Метод возвращает строку. Если участника с таким идентификатором нет, классы `User`, `Group`, `SocnetGroup`, `Department`, `StructureDepartment` и `StructureTeam` возвращают пустую строку.

| Класс | Название |
| --- | --- |
| `User` | Имя и фамилия через пробел. Если оба поля пустые — логин |
| `Group`, `SocnetGroup` | Название группы |
| `Department` | Название отдела из структуры модуля `intranet` |
| `StructureDepartment`, `StructureTeam` | Название узла структуры модуля `humanresources` |
| `AccessDirector`, `AccessDeputy`, `UserAll`, `AccessTeamDirector`, `AccessTeamDeputy`, `AccessTeamEmployee` | Название объединения из языкового файла модуля `main`, например «Руководителям» или «Всем сотрудникам». Название не зависит от идентификатора |
| `Other` | Пустая строка |

## Особенности

Метод не экранирует название. Перед выводом в HTML обработайте его функцией `htmlspecialcharsbx`.

## Примеры

**Пример.** Код создает временную группу `demo_api_group` и выводит названия трех участников: группы и двух объединений. Блок `finally` удаляет группу:

```php
<?php
use Bitrix\Main\Access\AccessCode;
use Bitrix\Main\UI\AccessRights\DataProvider;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$groupId = (int)(new CGroup())->Add([
    'NAME' => 'demo_api_group',
    'ACTIVE' => 'Y',
]);

try
{
    $provider = new DataProvider();

    foreach (['G' . $groupId, 'AD', 'AE'] as $code)
    {
        $accessCode = new AccessCode($code);
        $entity = $provider->getEntity($accessCode->getEntityType(), $accessCode->getEntityId());

        echo htmlspecialcharsbx($entity->getName()) . PHP_EOL;
    }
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
demo_api_group
Руководителям
Всем сотрудникам
```

Названия объединений зависят от языка. На сайте с английским языком интерфейса они другие.

## Смотрите также

- [AccessRightEntityInterface::getMetaData](get-meta-data.md)
- [AccessRightEntityInterface::exists](exists.md)
