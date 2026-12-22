---
title: Получить валидаторы идентификатора сайта UserCounterTable::validateSiteId
description: Метод UserCounterTable::validateSiteId возвращает валидаторы поля SITE_ID — проверку, что значение не длиннее двух символов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserCounterTable::validateSiteId` возвращает валидаторы поля `SITE_ID` — идентификатора сайта, к которому относится счетчик. Карта полей указывает метод в ключе `validation` поля, и ORM вызывает его сама.

Сигнатура метода в классе `Bitrix\Main\UserCounterTable`:

```php
public static function validateSiteId()
```

## Возвращаемое значение

Метод возвращает массив из одного объекта [LengthValidator](../orm/fields/validators/length-validator/index.md). Значение длиной до двух символов проходит проверку. Валидатор не проверяет минимальную длину.

## Особенности

- Валидатор работает при записи через [add](../orm/data/data-manager/add.md) и [update](../orm/data/data-manager/update.md) и при проверке через [checkFields](../orm/data/data-manager/check-fields.md). Если значение длиннее двух символов, результат содержит ошибку с кодом `BX_INVALID_VALUE`.
- Пустая строка проходит проверку, потому что у валидатора нет минимальной длины.
- Значение `**` — счетчик для всех сайтов — тоже проходит проверку, потому что в нем два символа.

## Примеры

**Пример 1.** Код выводит класс валидатора и его максимальную длину:

```php
<?php
use Bitrix\Main\UserCounterTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (UserCounterTable::validateSiteId() as $validator)
{
    echo get_class($validator) . ' ' . $validator->getMax();
}
```

Код выведет `Bitrix\Main\ORM\Fields\Validators\LengthValidator 2`.

**Пример 2.** Код проверяет запись со значением поля `SITE_ID` длиной в три символа:

```php
<?php
use Bitrix\Main\ORM\Data\Result;
use Bitrix\Main\UserCounterTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = new Result();
UserCounterTable::checkFields($result, null, [
    'USER_ID' => 1,
    'SITE_ID' => 'abc',
    'CODE' => 'demo_api_counter',
]);

foreach ($result->getErrors() as $error)
{
    echo $error->getField()->getName() . ' ' . $error->getCode();
}
```

Код выведет `SITE_ID BX_INVALID_VALUE`.

## Смотрите также

- [UserCounterTable::validateCode](validate-code.md)
- [UserCounterTable::validateSent](validate-sent.md)
- [UserCounterTable::validateTag](validate-tag.md)
- [LengthValidator](../orm/fields/validators/length-validator/index.md)
