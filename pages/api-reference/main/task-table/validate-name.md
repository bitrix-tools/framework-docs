---
title: Получить валидаторы названия уровня TaskTable::validateName
description: Метод TaskTable::validateName возвращает валидаторы поля NAME — проверку, что название уровня доступа не длиннее 100 символов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `TaskTable::validateName` возвращает валидаторы поля `NAME` — названия уровня доступа. Карта полей указывает метод в ключе `validation` поля, и ORM вызывает его сама.

Сигнатура метода в классе `Bitrix\Main\TaskTable`:

```php
public static function validateName()
```

## Возвращаемое значение

Метод возвращает массив из одного объекта [LengthValidator](../orm/fields/validators/length-validator/index.md). Валидатор пропускает значение длиной до 100 символов. Минимальную длину он не проверяет.

## Особенности

- Валидатор работает при записи через [add](../orm/data/data-manager/add.md) и [update](../orm/data/data-manager/update.md) и при проверке через [checkFields](../orm/data/data-manager/check-fields.md). Если название длиннее 100 символов, результат содержит ошибку с кодом `BX_INVALID_VALUE`.
- Валидатор проверяет только длину. Уникальность названия проверяет метод `CTask::CheckFields` перед записью, потому что ограничения уникальности у поля нет.

## Примеры

**Пример 1.** Код выводит класс валидатора и его максимальную длину:

```php
<?php
use Bitrix\Main\TaskTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (TaskTable::validateName() as $validator)
{
    echo get_class($validator) . ' ' . $validator->getMax();
}
```

Код выведет `Bitrix\Main\ORM\Fields\Validators\LengthValidator 100`.

**Пример 2.** Код проверяет запись с названием уровня длиной 101 символ:

```php
<?php
use Bitrix\Main\ORM\Data\Result;
use Bitrix\Main\TaskTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = new Result();
TaskTable::checkFields($result, null, [
    'NAME' => str_repeat('a', 101),
    'MODULE_ID' => 'main',
    'SYS' => 'N',
]);

foreach ($result->getErrors() as $error)
{
    echo $error->getField()->getName() . ' ' . $error->getCode();
}
```

Код выведет `NAME BX_INVALID_VALUE`.

## Смотрите также

- [TaskTable](index.md)
- [TaskTable::validateModuleId](validate-module-id.md)
