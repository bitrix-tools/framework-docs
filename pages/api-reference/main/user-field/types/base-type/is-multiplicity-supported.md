---
title: Проверить, может ли поле быть множественным BaseType::isMultiplicitySupported
description: Метод BaseType::isMultiplicitySupported сообщает, может ли пользовательское поле этого типа хранить несколько значений. По умолчанию возвращает true.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `BaseType::isMultiplicitySupported` сообщает, может ли поле этого типа быть множественным. Переопределите его и верните `false`, если компонент типа умеет выводить только одно значение.

Административная форма пользовательского поля вызывает метод и скрывает флажок множественности, если получила `false`. Форма полей CRM тоже учитывает этот результат.

Сигнатура метода в классе `Bitrix\Main\UserField\Types\BaseType`:

```php
public static function isMultiplicitySupported(): bool
```

## Параметры

Нет параметров.

## Возвращаемое значение

Метод возвращает `true`. Наследник может вернуть `false`. В модуле `main` так делает класс `BooleanType`.

## Особенности

Метод влияет только на формы. При создании поля через API метод `CUserTypeEntity::Add` не вызывает `isMultiplicitySupported` и сохраняет `MULTIPLE` = `Y` для любого типа. Если ваш код создает поля, вызывайте `isMultiplicitySupported` перед созданием поля.

## Примеры

**Пример.** Код перед созданием поля проверяет, можно ли сделать его множественным:

```php
<?php
use Bitrix\Main\UserField\Types\BaseType;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

global $USER_FIELD_MANAGER;

foreach (['string', 'boolean'] as $typeId)
{
    $className = $USER_FIELD_MANAGER->GetUserType($typeId)['CLASS_NAME'];

    // Тип может не наследовать BaseType, тогда метода у него нет
    $isSupported =
        !is_subclass_of($className, BaseType::class)
        || $className::isMultiplicitySupported()
    ;

    echo $typeId . ': ' . ($isSupported ? 'да' : 'нет') . PHP_EOL;
}
```

Код выведет:

```text
string: да
boolean: нет
```

## Смотрите также

- [isMandatorySupported](is-mandatory-supported.md)
- [getDbColumnType](get-db-column-type.md)
