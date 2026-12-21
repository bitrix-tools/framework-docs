---
title: Получить валидаторы буквы уровня TaskTable::validateLetter
description: Метод TaskTable::validateLetter возвращает валидаторы поля LETTER — проверку, что буква уровня занимает не больше одного символа.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `TaskTable::validateLetter` возвращает валидаторы поля `LETTER` — буквы уровня доступа. Карта полей указывает метод в ключе `validation` поля, и ORM вызывает его сама.

Сигнатура метода в классе `Bitrix\Main\TaskTable`:

```php
public static function validateLetter()
```

## Возвращаемое значение

Метод возвращает массив из одного объекта [LengthValidator](../orm/fields/validators/length-validator/index.md). Валидатор пропускает значение длиной до одного символа. Пустое значение он тоже пропускает, потому что минимальную длину не проверяет.

## Особенности

- Валидатор работает при записи через [add](../orm/data/data-manager/add.md) и [update](../orm/data/data-manager/update.md) и при проверке через [checkFields](../orm/data/data-manager/check-fields.md). Если буква длиннее одного символа, результат содержит ошибку с кодом `BX_INVALID_VALUE`.
- Валидатор проверяет только длину. Формат буквы проверяет метод `CTask::CheckFields` шаблоном `/[^A-Z]/i` и приводит значение к верхнему регистру.

## Примеры

**Пример 1.** Код выводит класс валидатора и его максимальную длину:

```php
<?php
use Bitrix\Main\TaskTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (TaskTable::validateLetter() as $validator)
{
    echo get_class($validator) . ' ' . $validator->getMax();
}
```

Код выведет `Bitrix\Main\ORM\Fields\Validators\LengthValidator 1`.

**Пример 2.** Код проверяет запись с буквой уровня из двух символов:

```php
<?php
use Bitrix\Main\ORM\Data\Result;
use Bitrix\Main\TaskTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = new Result();
TaskTable::checkFields($result, null, [
    'NAME' => 'demo_level',
    'LETTER' => 'RR',
    'MODULE_ID' => 'main',
    'SYS' => 'N',
]);

foreach ($result->getErrors() as $error)
{
    echo $error->getField()->getName() . ' ' . $error->getCode();
}
```

Код выведет `LETTER BX_INVALID_VALUE`.

## Смотрите также

- [TaskTable](index.md)
- [TaskTable::validateSys](validate-sys.md)
