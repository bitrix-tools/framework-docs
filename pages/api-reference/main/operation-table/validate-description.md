---
title: Получить валидаторы описания операции OperationTable::validateDescription
description: Метод OperationTable::validateDescription возвращает валидаторы поля DESCRIPTION — проверку, что значение не длиннее 255 символов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `OperationTable::validateDescription` возвращает валидаторы поля `DESCRIPTION` — описания операции. Карта полей указывает метод в ключе `validation` поля, и ORM вызывает его сама.

Сигнатура метода в классе `Bitrix\Main\OperationTable`:

```php
public static function validateDescription()
```

## Возвращаемое значение

Метод возвращает массив из одного объекта [LengthValidator](../orm/fields/validators/length-validator/index.md). Значение длиной до 255 символов проходит проверку. Валидатор не проверяет минимальную длину.

## Особенности

- Валидатор работает при записи через [add](../orm/data/data-manager/add.md) и [update](../orm/data/data-manager/update.md) и при проверке через [checkFields](../orm/data/data-manager/check-fields.md). Если значение длиннее 255 символов, результат содержит ошибку с кодом `BX_INVALID_VALUE`.
- Пустая строка проходит проверку, потому что у валидатора нет минимальной длины.
- Методы `COperation::GetLangTitle` и `COperation::GetLangDescription` берут название и описание операции из языкового файла модуля. Если в языковом файле описания нет, метод `COperation::GetLangDescription` возвращает описание из второго параметра. В этот параметр передают значение поля `DESCRIPTION`.

## Примеры

**Пример 1.** Код выводит класс валидатора и его максимальную длину:

```php
<?php
use Bitrix\Main\OperationTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (OperationTable::validateDescription() as $validator)
{
    echo get_class($validator) . ' ' . $validator->getMax();
}
```

Код выведет `Bitrix\Main\ORM\Fields\Validators\LengthValidator 255`.

**Пример 2.** Код проверяет запись со значением поля `DESCRIPTION` длиной 256 символов:

```php
<?php
use Bitrix\Main\OperationTable;
use Bitrix\Main\ORM\Data\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = new Result();
OperationTable::checkFields($result, null, [
    'NAME' => 'demo_api_operation',
    'MODULE_ID' => 'main',
    'DESCRIPTION' => str_repeat('a', 256),
]);

foreach ($result->getErrors() as $error)
{
    echo $error->getField()->getName() . ' ' . $error->getCode();
}
```

Код выведет `DESCRIPTION BX_INVALID_VALUE`.

## Смотрите также

- [OperationTable::validateName](validate-name.md)
- [OperationTable::validateModuleId](validate-module-id.md)
- [OperationTable::validateBinding](validate-binding.md)
- [LengthValidator](../orm/fields/validators/length-validator/index.md)
