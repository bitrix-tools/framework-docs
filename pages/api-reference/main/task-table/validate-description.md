---
title: Получить валидаторы описания уровня TaskTable::validateDescription
description: Метод TaskTable::validateDescription возвращает валидаторы поля DESCRIPTION — проверку, что описание уровня доступа не длиннее 255 символов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `TaskTable::validateDescription` возвращает валидаторы поля `DESCRIPTION` — описания уровня доступа. Карта полей указывает метод в ключе `validation` поля, и ORM вызывает его сама.

Сигнатура метода в классе `Bitrix\Main\TaskTable`:

```php
public static function validateDescription()
```

## Возвращаемое значение

Метод возвращает массив из одного объекта [LengthValidator](../orm/fields/validators/length-validator/index.md). Валидатор пропускает значение длиной до 255 символов. Минимальную длину он не проверяет.

## Особенности

- Валидатор работает при записи через [add](../orm/data/data-manager/add.md) и [update](../orm/data/data-manager/update.md) и при проверке через [checkFields](../orm/data/data-manager/check-fields.md). Если описание длиннее 255 символов, результат содержит ошибку с кодом `BX_INVALID_VALUE`.
- Поле не обязательное. Валидатор проверяет только длину.

## Примеры

**Пример 1.** Код выводит класс валидатора и его максимальную длину:

```php
<?php
use Bitrix\Main\TaskTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (TaskTable::validateDescription() as $validator)
{
    echo get_class($validator) . ' ' . $validator->getMax();
}
```

Код выведет `Bitrix\Main\ORM\Fields\Validators\LengthValidator 255`.

**Пример 2.** Код проверяет запись с описанием уровня длиной 256 символов:

```php
<?php
use Bitrix\Main\ORM\Data\Result;
use Bitrix\Main\TaskTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = new Result();
TaskTable::checkFields($result, null, [
    'NAME' => 'demo_level',
    'MODULE_ID' => 'main',
    'SYS' => 'N',
    'DESCRIPTION' => str_repeat('a', 256),
]);

foreach ($result->getErrors() as $error)
{
    echo $error->getField()->getName() . ' ' . $error->getCode();
}
```

Код выведет `DESCRIPTION BX_INVALID_VALUE`.

## Смотрите также

- [TaskTable](index.md)
- [TaskTable::validateName](validate-name.md)
