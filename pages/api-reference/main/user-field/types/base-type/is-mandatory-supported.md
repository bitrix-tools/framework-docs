---
title: Проверить, может ли поле быть обязательным BaseType::isMandatorySupported
description: Метод BaseType::isMandatorySupported сообщает, поддерживает ли тип пользовательского поля признак обязательности. По умолчанию возвращает true.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `BaseType::isMandatorySupported` сообщает, может ли поле этого типа быть обязательным. Переопределите его и верните `false`, если у поля всегда есть значение. Например, так делает класс `BooleanType`. Его флажок всегда хранит «да» или «нет».

Если метод возвращает `false`, ядро:

- скрывает флажок обязательности в административной форме пользовательского поля,
- не считает значение пустым, когда метод менеджера `CheckFields` проверяет обязательные поля.

Сигнатура метода в классе `Bitrix\Main\UserField\Types\BaseType`:

```php
public static function isMandatorySupported(): bool
```

## Параметры

Нет параметров.

## Возвращаемое значение

Метод возвращает `true`. Наследник может вернуть `false`.

## Особенности

- Метод `CUserTypeEntity::Add` не проверяет `isMandatorySupported` и сохраняет `MANDATORY` = `Y` для любого типа.
- Для множественного поля `CheckFields` все равно сообщает об ошибке, если значение — пустой массив или не массив.
- Если базовый тип поля — `file`, `CheckFields` проверяет наличие файла и не вызывает `isMandatorySupported`.

## Примеры

**Пример.** Код создает два обязательных поля и передает в них пустые строки. Тип `demo_unit` не поддерживает обязательность, поэтому менеджер сообщает только о поле типа `string`. В конце код удаляет все поля объекта `DEMO_API_UNIT`:

```php
<?php
use Bitrix\Main\EventManager;
use Bitrix\Main\UserField\Types\StringType;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUnitType extends StringType
{
    public const USER_TYPE_ID = 'demo_unit';

    public static function isMandatorySupported(): bool
    {
        return false;
    }
}

EventManager::getInstance()->addEventHandler(
    'main',
    'OnUserTypeBuildList',
    [DemoUnitType::class, 'getUserTypeDescription']
);

global $APPLICATION, $USER_FIELD_MANAGER;

$userTypeEntity = new CUserTypeEntity();
$types = [
    'UF_DEMO_API_UNIT' => 'demo_unit',
    'UF_DEMO_API_NAME' => 'string',
];

try
{
    foreach ($types as $fieldName => $typeId)
    {
        $userTypeEntity->Add([
            'ENTITY_ID' => 'DEMO_API_UNIT',
            'FIELD_NAME' => $fieldName,
            'USER_TYPE_ID' => $typeId,
            'MANDATORY' => 'Y',
        ]);
    }

    $fields = ['UF_DEMO_API_UNIT' => '', 'UF_DEMO_API_NAME' => ''];

    if (!$USER_FIELD_MANAGER->CheckFields('DEMO_API_UNIT', null, $fields))
    {
        echo strip_tags($APPLICATION->GetException()->GetString());
    }
}
finally
{
    $userTypeEntity->DropEntity('DEMO_API_UNIT');
}
```

Код выведет `Не введено значение обязательного поля UF_DEMO_API_NAME.`

{% note warning "" %}

Передавайте в `DropEntity` только код тестового объекта. С кодом рабочего объекта, например `USER`, метод удалит все пользовательские поля этого объекта и таблицы с их значениями.

Пишите код объекта прописными латинскими буквами и не передавайте пустую строку. Метод убирает из кода объекта все символы, кроме `A-Z`, `0-9` и `_`. Если после этого код объекта пустой, метод удалит описания пользовательских полей всех объектов сайта. Так произойдет, например, со значением `user` и с пустой строкой.

{% endnote %}

## Смотрите также

- [isMultiplicitySupported](is-multiplicity-supported.md)
- [Как создать новое поле](../../../../../cms-basics/userfields.md#add-field)
