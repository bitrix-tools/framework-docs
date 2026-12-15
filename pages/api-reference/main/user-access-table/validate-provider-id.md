---
title: Получить валидаторы идентификатора провайдера UserAccessTable::validateProviderId
description: Метод UserAccessTable::validateProviderId возвращает валидаторы поля PROVIDER_ID — проверку, что идентификатор провайдера не длиннее 50 символов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserAccessTable::validateProviderId` возвращает валидаторы поля `PROVIDER_ID` — идентификатора провайдера кодов доступа. Карта полей указывает метод в ключе `validation` поля, и ORM вызывает его сама.

Сигнатура метода в классе `Bitrix\Main\UserAccessTable`:

```php
public static function validateProviderId()
```

## Возвращаемое значение

Метод возвращает массив из одного объекта [LengthValidator](../orm/fields/validators/length-validator/index.md). Валидатор пропускает значение длиной до 50 символов. Он не проверяет минимальную длину.

## Особенности

- Валидатор работает при записи через [add](../orm/data/data-manager/add.md) и [update](../orm/data/data-manager/update.md) и при проверке через [checkFields](../orm/data/data-manager/check-fields.md). Если значение длиннее 50 символов, результат содержит ошибку с кодом `BX_INVALID_VALUE`.
- Пустая строка проходит проверку, потому что у валидатора нет минимальной длины.

## Примеры

**Пример 1.** Код выводит класс валидатора и его максимальную длину:

```php
<?php
use Bitrix\Main\UserAccessTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (UserAccessTable::validateProviderId() as $validator)
{
    echo get_class($validator) . ' ' . $validator->getMax();
}
```

Код выведет `Bitrix\Main\ORM\Fields\Validators\LengthValidator 50`.

**Пример 2.** Код проверяет запись с идентификатором провайдера длиной 51 символ:

```php
<?php
use Bitrix\Main\ORM\Data\Result;
use Bitrix\Main\UserAccessTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = new Result();
UserAccessTable::checkFields($result, null, [
    'USER_ID' => 1,
    'PROVIDER_ID' => str_repeat('a', 51),
    'ACCESS_CODE' => 'U1',
]);

foreach ($result->getErrors() as $error)
{
    echo $error->getField()->getName() . ' ' . $error->getCode();
}
```

Код выведет `PROVIDER_ID BX_INVALID_VALUE`.

## Смотрите также

- [UserAccessTable::validateAccessCode](validate-access-code.md)
- [LengthValidator](../orm/fields/validators/length-validator/index.md)
