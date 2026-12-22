---
title: Получить валидаторы признака отправки UserCounterTable::validateSent
description: Метод UserCounterTable::validateSent возвращает валидаторы поля SENT — проверку, что значение не длиннее одного символа.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserCounterTable::validateSent` возвращает валидаторы поля `SENT` — признака того, что новое значение счетчика уже отправлено пользователю через модуль `pull`. Карта полей указывает метод в ключе `validation` поля, и ORM вызывает его сама.

Сигнатура метода в классе `Bitrix\Main\UserCounterTable`:

```php
public static function validateSent()
```

## Возвращаемое значение

Метод возвращает массив из одного объекта [LengthValidator](../orm/fields/validators/length-validator/index.md). Значение длиной до одного символа проходит проверку. Валидатор не проверяет минимальную длину.

## Особенности

- Валидатор работает при записи через [add](../orm/data/data-manager/add.md) и [update](../orm/data/data-manager/update.md) и при проверке через [checkFields](../orm/data/data-manager/check-fields.md). Если значение длиннее одного символа, результат содержит ошибку с кодом `BX_INVALID_VALUE`.
- Пустая строка проходит проверку, потому что у валидатора нет минимальной длины.

## Примеры

**Пример 1.** Код выводит класс валидатора и его максимальную длину:

```php
<?php
use Bitrix\Main\UserCounterTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (UserCounterTable::validateSent() as $validator)
{
    echo get_class($validator) . ' ' . $validator->getMax();
}
```

Код выведет `Bitrix\Main\ORM\Fields\Validators\LengthValidator 1`.

**Пример 2.** Код проверяет запись со значением поля `SENT` длиной в два символа:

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
    'SENT' => '10',
]);

foreach ($result->getErrors() as $error)
{
    echo $error->getField()->getName() . ' ' . $error->getCode();
}
```

Код выведет `SENT BX_INVALID_VALUE`.

## Смотрите также

- [UserCounterTable::validateSiteId](validate-site-id.md)
- [UserCounterTable::validateCode](validate-code.md)
- [UserCounterTable::validateTag](validate-tag.md)
- [LengthValidator](../orm/fields/validators/length-validator/index.md)
