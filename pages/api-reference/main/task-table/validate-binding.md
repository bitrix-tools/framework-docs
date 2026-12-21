---
title: Получить валидаторы привязки уровня TaskTable::validateBinding
description: Метод TaskTable::validateBinding возвращает валидаторы поля BINDING — проверку, что привязка уровня доступа не длиннее 50 символов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `TaskTable::validateBinding` возвращает валидаторы поля `BINDING` — привязки уровня доступа. Карта полей указывает метод в ключе `validation` поля, и ORM вызывает его сама.

Сигнатура метода в классе `Bitrix\Main\TaskTable`:

```php
public static function validateBinding()
```

## Возвращаемое значение

Метод возвращает массив из одного объекта [LengthValidator](../orm/fields/validators/length-validator/index.md). Валидатор пропускает значение длиной до 50 символов. Минимальную длину он не проверяет.

## Особенности

- Валидатор работает при записи через [add](../orm/data/data-manager/add.md) и [update](../orm/data/data-manager/update.md) и при проверке через [checkFields](../orm/data/data-manager/check-fields.md). Если привязка длиннее 50 символов, результат содержит ошибку с кодом `BX_INVALID_VALUE`.
- Валидатор проверяет только длину. Значение `module` для уровня прав на модуль подставляет метод `CTask::CheckFields`, если привязку не передали. Уровни прав на файлы и папки главного модуля, например `fm_folder_access_denied`, объявляют привязку `file`.

## Примеры

**Пример 1.** Код выводит класс валидатора и его максимальную длину:

```php
<?php
use Bitrix\Main\TaskTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (TaskTable::validateBinding() as $validator)
{
    echo get_class($validator) . ' ' . $validator->getMax();
}
```

Код выведет `Bitrix\Main\ORM\Fields\Validators\LengthValidator 50`.

**Пример 2.** Код проверяет запись с привязкой длиной 51 символ:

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
    'BINDING' => str_repeat('b', 51),
]);

foreach ($result->getErrors() as $error)
{
    echo $error->getField()->getName() . ' ' . $error->getCode();
}
```

Код выведет `BINDING BX_INVALID_VALUE`.

## Смотрите также

- [TaskTable](index.md)
- [TaskTable::validateModuleId](validate-module-id.md)
