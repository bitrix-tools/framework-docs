---
title: Подключить пользовательские поля к ORM-классу UserFieldTable::attachFields
description: Метод UserFieldTable::attachFields добавляет в описание ORM-класса пользовательские поля UF_* указанного объекта, чтобы выбирать их и фильтровать по ним.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserFieldTable::attachFields` добавляет пользовательские поля `UF_*` в объект `Entity` — описание ORM-класса. После этого поля можно указывать в `select`, `filter` и `order`.

ORM сама вызывает этот метод в двух случаях:

- метод [getUfId](../orm/data/data-manager/get-uf-id.md) класса вернул код объекта,
- обработчик события `onUserTypeEntityOrmMap` модуля `main` связал класс с кодом объекта.

Для своих классов переопределяйте `getUfId`. Вызывайте `attachFields` вручную, только если нужно читать поля через класс, который вы не можете изменить.

Сигнатура метода в классе `Bitrix\Main\UserFieldTable`:

```php
public static function attachFields(ORM\Entity $entity, $ufId)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| entity\* | `Bitrix\Main\ORM\Entity` | Задает описание ORM-класса, которое возвращает метод [getEntity](../orm/data/data-manager/get-entity.md) |
| ufId\* | `string` | Задает код объекта пользовательских полей — значение `ENTITY_ID`, например `BLOG_POST`. Только заглавные буквы, цифры и `_` |

Тип параметра `ufId` в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает. Он добавляет в описание ORM-класса такие поля:

| Поле | Класс | Описание |
| --- | --- | --- |
| `UTS_OBJECT` | `Reference` | Связь со значениями полей по идентификатору записи `ID` |
| `UF_<КОД>` | `UserTypeField` | Значение пользовательского поля. Для множественного поля — массив |
| `UF_<КОД>_SINGLE` | `ExpressionField` | Одно значение множественного поля. Выборка возвращает отдельную строку для каждого значения. Поле есть только у множественных полей |

Если тип поля объявляет свои связи, метод добавляет и их. Например, тип `hlblock` добавляет связь `UF_<КОД>_REF` с записью highload-блока. Метод добавляет такие связи только для немножественных полей.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Обработчик типа не создает поле ORM сам, а его базовый тип неизвестен |

## Особенности

- У ORM-класса должно быть поле `ID` с целочисленным идентификатором. По нему метод связывает запись со значениями полей.
- Если у объекта нет пользовательских полей, метод не меняет описание.
- Метод не проверяет код объекта. Если в коде есть строчные буквы, менеджер полей удаляет их и не находит объект. В этом случае метод не добавляет поля.
- Метод не сохраняет код объекта в описании ORM-класса. Поля можно только читать. Если передать ключ `UF_*` в `add` или `update`, PHP выдаст ошибку `TypeError`. Метод `delete` не удаляет значения полей. Записывайте и удаляйте значения через менеджер полей `$USER_FIELD_MANAGER`.
- Повторный вызов для того же описания выдает предупреждения PHP о том, что поля уже есть. Не вызывайте метод для классов, которые вернули код из `getUfId` или связаны с кодом объекта через событие `onUserTypeEntityOrmMap`.

## Примеры

**Пример.** Код объявляет ORM-класс без метода `getUfId`, создает для него таблицу и пользовательское поле. Затем код подключает поле, записывает значение через менеджер полей и находит запись по этому значению. В конце код удаляет все поля объекта `DEMO_API_UNIT`, их значения и таблицу:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\StringField;
use Bitrix\Main\UserFieldTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUnitTable extends DataManager
{
    public static function getTableName()
    {
        return 'demo_api_units';
    }

    public static function getMap()
    {
        return [
            (new IntegerField('ID'))->configurePrimary()->configureAutocomplete(),
            new StringField('NAME'),
        ];
    }
}

global $USER_FIELD_MANAGER;

$connection = Application::getConnection();
$userTypeEntity = new CUserTypeEntity();
$entity = DemoUnitTable::getEntity();

$entity->createDbTable();

try
{
    $userTypeEntity->Add([
        'ENTITY_ID' => 'DEMO_API_UNIT',
        'FIELD_NAME' => 'UF_DEMO_API_CODE',
        'USER_TYPE_ID' => 'string',
    ]);

    UserFieldTable::attachFields($entity, 'DEMO_API_UNIT');

    $unitId = DemoUnitTable::add(['NAME' => 'Килограмм'])->getId();
    $USER_FIELD_MANAGER->Update('DEMO_API_UNIT', $unitId, ['UF_DEMO_API_CODE' => 'kg']);

    $unit = DemoUnitTable::getList([
        'select' => ['NAME', 'UF_DEMO_API_CODE'],
        'filter' => ['=UF_DEMO_API_CODE' => 'kg'],
    ])->fetch();

    echo $unit['NAME'] . ' ' . $unit['UF_DEMO_API_CODE'];
}
finally
{
    $userTypeEntity->DropEntity('DEMO_API_UNIT');

    if ($connection->isTableExists('demo_api_units'))
    {
        $connection->dropTable('demo_api_units');
    }
}
```

Код выведет `Килограмм kg`.

{% note warning "" %}

Передавайте в `DropEntity` только код тестового объекта. С кодом рабочего объекта, например `USER`, метод удалит все пользовательские поля этого объекта и таблицы с их значениями.

Пишите код объекта прописными латинскими буквами и не передавайте пустую строку. Метод убирает из кода объекта все символы, кроме `A-Z`, `0-9` и `_`. Если после этого код объекта пустой, метод удалит описания пользовательских полей всех объектов сайта. Так произойдет, например, со значением `user` и с пустой строкой.

{% endnote %}

## Смотрите также

- [DataManager::getUfId](../orm/data/data-manager/get-uf-id.md)
- [Entity::postInitialize](../orm/entity/post-initialize.md)
- [Пользовательские поля](../../../cms-basics/userfields.md#orm-uf)
