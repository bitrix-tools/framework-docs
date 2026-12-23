---
title: Создать участника по идентификатору AccessRightEntityInterface::__construct
description: Конструктор AccessRightEntityInterface::__construct создает участника интерфейса настройки прав по идентификатору. Реализации ядра сразу загружают данные участника и кешируют их до конца выполнения скрипта.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `AccessRightEntityInterface::__construct` создает участника по идентификатору — пользователя, группу, отдел или узел структуры. Интерфейс объявляет конструктор, поэтому код создает любую реализацию одинаково — `new $class($id)`. Метод [DataProvider::getEntity](../../data-provider/get-entity.md) создает объекты именно так.

Сигнатура конструктора в интерфейсе `Bitrix\Main\UI\AccessRights\Entity\AccessRightEntityInterface`:

```php
public function __construct(int $id);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| id\* | `int` | Задает идентификатор участника, например идентификатор пользователя или группы. У объединений вроде «Руководителям» идентификатор может быть `0` — тогда объединение не привязано к узлу структуры |

## Особенности

- Конструктор класса [EntityBase](../entity-base/index.md) запоминает идентификатор и сразу вызывает метод `loadModel`, который загружает данные участника. Все реализации ядра наследуют этот конструктор.
- Конструктор не проверяет, есть ли участник с таким идентификатором. Если участника нет, конструктор все равно создает объект, а метод [exists](exists.md) возвращает `false`.
- Классы `User`, `Group`, `SocnetGroup`, классы узлов структуры и объединений руководителей и команд хранят загруженные данные в статическом кеше класса. Второй объект с тем же идентификатором не обращается к базе данных и получает данные из кеша, даже если участника за это время изменили или удалили. Кеш живет до конца выполнения скрипта.
- Класс `Department` загружает отдел из структуры модуля `intranet` методом `CIntranetUtils::GetStructure`. Класс `Other` ничего не загружает.

## Примеры

**Пример.** Код создает временную группу `demo_api_group`, получает ее название через объект `Group`, переименовывает группу и создает второй объект. Второй объект берет название из кеша. Блок `finally` удаляет группу:

```php
<?php
use Bitrix\Main\UI\AccessRights\Entity\Group;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$group = new CGroup();
$groupId = (int)$group->Add([
    'NAME' => 'demo_api_group',
    'ACTIVE' => 'Y',
]);

try
{
    echo (new Group($groupId))->getName() . PHP_EOL;

    $group->Update($groupId, ['NAME' => 'demo_api_group_renamed']);

    echo (new Group($groupId))->getName() . PHP_EOL;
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
demo_api_group
```

Второй объект вывел прежнее название, потому что класс `Group` загрузил данные группы при создании первого объекта.

## Смотрите также

- [AccessRightEntityInterface::exists](exists.md)
- [DataProvider::getEntity](../../data-provider/get-entity.md)
