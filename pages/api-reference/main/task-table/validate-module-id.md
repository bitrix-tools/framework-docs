---
title: Получить валидаторы идентификатора модуля TaskTable::validateModuleId
description: Метод TaskTable::validateModuleId возвращает валидаторы поля MODULE_ID — проверку, что идентификатор модуля уровня доступа не длиннее 50 символов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `TaskTable::validateModuleId` возвращает валидаторы поля `MODULE_ID` — идентификатора модуля, которому принадлежит уровень доступа. Карта полей указывает метод в ключе `validation` поля, и ORM вызывает его сама.

Сигнатура метода в классе `Bitrix\Main\TaskTable`:

```php
public static function validateModuleId()
```

## Возвращаемое значение

Метод возвращает массив из одного объекта [LengthValidator](../orm/fields/validators/length-validator/index.md). Валидатор пропускает значение длиной до 50 символов. Минимальную длину он не проверяет.

## Особенности

- Валидатор работает при записи через [add](../orm/data/data-manager/add.md) и [update](../orm/data/data-manager/update.md) и при проверке через [checkFields](../orm/data/data-manager/check-fields.md). Если идентификатор длиннее 50 символов, результат содержит ошибку с кодом `BX_INVALID_VALUE`.
- Валидатор проверяет только длину. Существование модуля с таким идентификатором он не проверяет.

## Примеры

**Пример 1.** Код выводит класс валидатора и его максимальную длину:

```php
<?php
use Bitrix\Main\TaskTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (TaskTable::validateModuleId() as $validator)
{
    echo get_class($validator) . ' ' . $validator->getMax();
}
```

Код выведет `Bitrix\Main\ORM\Fields\Validators\LengthValidator 50`.

**Пример 2.** Код проверяет запись с идентификатором модуля длиной 51 символ:

```php
<?php
use Bitrix\Main\ORM\Data\Result;
use Bitrix\Main\TaskTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = new Result();
TaskTable::checkFields($result, null, [
    'NAME' => 'demo_level',
    'MODULE_ID' => str_repeat('m', 51),
    'SYS' => 'N',
]);

foreach ($result->getErrors() as $error)
{
    echo $error->getField()->getName() . ' ' . $error->getCode();
}
```

Код выведет `MODULE_ID BX_INVALID_VALUE`.

## Смотрите также

- [TaskTable](index.md)
- [TaskTable::validateName](validate-name.md)
