---
title: Получить валидаторы признака системного уровня TaskTable::validateSys
description: Метод TaskTable::validateSys возвращает валидаторы поля SYS — проверку, что признак системного уровня занимает не больше одного символа.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `TaskTable::validateSys` возвращает валидаторы поля `SYS` — признака системного уровня доступа. Карта полей указывает метод в ключе `validation` поля, и ORM вызывает его сама.

Сигнатура метода в классе `Bitrix\Main\TaskTable`:

```php
public static function validateSys()
```

## Возвращаемое значение

Метод возвращает массив из одного объекта [LengthValidator](../orm/fields/validators/length-validator/index.md). Валидатор пропускает значение длиной до одного символа. Минимальную длину он не проверяет.

## Особенности

- Валидатор работает при записи через [add](../orm/data/data-manager/add.md) и [update](../orm/data/data-manager/update.md) и при проверке через [checkFields](../orm/data/data-manager/check-fields.md). Если значение длиннее одного символа, результат содержит ошибку с кодом `BX_INVALID_VALUE`.
- Валидатор проверяет только длину. Значение `Y` записывает метод `CTask::AddFromArray` для уровня, который создает модуль, а метод `CTask::CheckFields` заменяет любое другое значение на `N`.

## Примеры

**Пример 1.** Код выводит класс валидатора и его максимальную длину:

```php
<?php
use Bitrix\Main\TaskTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (TaskTable::validateSys() as $validator)
{
    echo get_class($validator) . ' ' . $validator->getMax();
}
```

Код выведет `Bitrix\Main\ORM\Fields\Validators\LengthValidator 1`.

**Пример 2.** Код проверяет запись с признаком системного уровня из двух символов:

```php
<?php
use Bitrix\Main\ORM\Data\Result;
use Bitrix\Main\TaskTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = new Result();
TaskTable::checkFields($result, null, [
    'NAME' => 'demo_level',
    'MODULE_ID' => 'main',
    'SYS' => 'NN',
]);

foreach ($result->getErrors() as $error)
{
    echo $error->getField()->getName() . ' ' . $error->getCode();
}
```

Код выведет `SYS BX_INVALID_VALUE`.

## Смотрите также

- [TaskTable](index.md)
- [TaskTable::validateLetter](validate-letter.md)
