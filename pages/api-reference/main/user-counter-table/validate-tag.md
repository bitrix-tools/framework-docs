---
title: Получить валидаторы тега счетчика UserCounterTable::validateTag
description: Метод UserCounterTable::validateTag возвращает валидаторы поля TAG — проверку, что значение не длиннее 255 символов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserCounterTable::validateTag` возвращает валидаторы поля `TAG` — тега счетчика. Карта полей указывает метод в ключе `validation` поля, и ORM вызывает его сама.

Сигнатура метода в классе `Bitrix\Main\UserCounterTable`:

```php
public static function validateTag()
```

## Возвращаемое значение

Метод возвращает массив из одного объекта [LengthValidator](../orm/fields/validators/length-validator/index.md). Значение длиной до 255 символов проходит проверку. Валидатор не проверяет минимальную длину.

## Особенности

- Валидатор работает при записи через [add](../orm/data/data-manager/add.md) и [update](../orm/data/data-manager/update.md) и при проверке через [checkFields](../orm/data/data-manager/check-fields.md). Если значение длиннее 255 символов, результат содержит ошибку с кодом `BX_INVALID_VALUE`.
- Пустая строка проходит проверку, потому что у валидатора нет минимальной длины.

## Примеры

**Пример 1.** Код выводит класс валидатора и его максимальную длину:

```php
<?php
use Bitrix\Main\UserCounterTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (UserCounterTable::validateTag() as $validator)
{
    echo get_class($validator) . ' ' . $validator->getMax();
}
```

Код выведет `Bitrix\Main\ORM\Fields\Validators\LengthValidator 255`.

**Пример 2.** Код проверяет запись со значением поля `TAG` длиной 256 символов:

```php
<?php
use Bitrix\Main\ORM\Data\Result;
use Bitrix\Main\UserCounterTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = new Result();
UserCounterTable::checkFields($result, null, [
    'USER_ID' => 1,
    'SITE_ID' => '**',
    'CODE' => 'demo_api_counter',
    'TAG' => str_repeat('a', 256),
]);

foreach ($result->getErrors() as $error)
{
    echo $error->getField()->getName() . ' ' . $error->getCode();
}
```

Код выведет `TAG BX_INVALID_VALUE`.

## Смотрите также

- [UserCounterTable::validateSiteId](validate-site-id.md)
- [UserCounterTable::validateCode](validate-code.md)
- [UserCounterTable::validateSent](validate-sent.md)
- [LengthValidator](../orm/fields/validators/length-validator/index.md)
