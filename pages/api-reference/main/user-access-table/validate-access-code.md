---
title: Получить валидаторы кода доступа UserAccessTable::validateAccessCode
description: Метод UserAccessTable::validateAccessCode возвращает валидаторы поля ACCESS_CODE — проверку, что код доступа не длиннее 100 символов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserAccessTable::validateAccessCode` возвращает валидаторы поля `ACCESS_CODE` — кода доступа пользователя. Карта полей указывает метод в ключе `validation` поля, и ORM вызывает его сама.

Сигнатура метода в классе `Bitrix\Main\UserAccessTable`:

```php
public static function validateAccessCode()
```

## Возвращаемое значение

Метод возвращает массив из одного объекта [LengthValidator](../orm/fields/validators/length-validator/index.md). Валидатор пропускает значение длиной до 100 символов. Он не проверяет минимальную длину.

## Особенности

- Валидатор работает при записи через [add](../orm/data/data-manager/add.md) и [update](../orm/data/data-manager/update.md) и при проверке через [checkFields](../orm/data/data-manager/check-fields.md). Если код длиннее 100 символов, результат содержит ошибку с кодом `BX_INVALID_VALUE`.
- Валидатор проверяет только длину. Чтобы проверить формат кода, например `U1` или `G1`, вызовите метод [AccessCode::isValid](../access/access-code/is-valid.md).

## Примеры

**Пример 1.** Код выводит класс валидатора и его максимальную длину:

```php
<?php
use Bitrix\Main\UserAccessTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (UserAccessTable::validateAccessCode() as $validator)
{
    echo get_class($validator) . ' ' . $validator->getMax();
}
```

Код выведет `Bitrix\Main\ORM\Fields\Validators\LengthValidator 100`.

**Пример 2.** Код проверяет запись с кодом доступа длиной 101 символ:

```php
<?php
use Bitrix\Main\ORM\Data\Result;
use Bitrix\Main\UserAccessTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = new Result();
UserAccessTable::checkFields($result, null, [
    'USER_ID' => 1,
    'PROVIDER_ID' => 'user',
    'ACCESS_CODE' => str_repeat('U', 101),
]);

foreach ($result->getErrors() as $error)
{
    echo $error->getField()->getName() . ' ' . $error->getCode();
}
```

Код выведет `ACCESS_CODE BX_INVALID_VALUE`.

## Смотрите также

- [UserAccessTable::validateProviderId](validate-provider-id.md)
- [AccessCode](../access/access-code/index.md)
