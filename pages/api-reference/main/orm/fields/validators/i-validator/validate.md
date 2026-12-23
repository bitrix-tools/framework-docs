---
title: Проверить значение поля IValidator::validate
description: Метод IValidator::validate проверяет значение поля и возвращает true, текст ошибки или объект EntityError.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `IValidator::validate` проверяет значение поля. Метод объявлен в интерфейсе, реализуют его валидаторы. Ядро вызывает метод из [Field::validateValue](../../field/validate-value.md), когда проверяет данные перед записью.

Сигнатура метода в интерфейсе `Bitrix\Main\ORM\Fields\Validators\IValidator`:

```php
public function validate($value, $primary, array $row, Field $field)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `mixed` | Проверяемое значение поля |
| primary\* | `mixed` | Первичный ключ записи. При добавлении записи равен `null` |
| row\* | `array` | Данные записи целиком |
| field\* | `Bitrix\Main\ORM\Fields\Field` | Поле, к которому подключен валидатор |

Сигнатура PHP не объявляет типы `value` и `primary`.

## Возвращаемое значение

Метод возвращает `true`, если значение подходит. Строка считается текстом ошибки: ядро оборачивает ее в [FieldError](../../field-error/index.md) с кодом `INVALID_VALUE`. Объект `EntityError` добавляется в результат как есть. Любое другое значение, кроме `true`, например `false`, тоже дает ошибку `FieldError`, но без текста — поэтому возвращайте строку.

## Особенности

- Для значения типа `Bitrix\Main\DB\SqlExpression` валидаторы не вызываются: [Field::validateValue](../../field/validate-value.md) сразу возвращает результат.
- Метод `Field::validateValue` обходит все валидаторы поля и не останавливается на первой ошибке.
- Аргумент `row` типизирован как `array`, поэтому валидатор не может принять `null` вместо данных записи.
- При добавлении записи `DataManager` передает в проверку `null` вместо первичного ключа, при обновлении — ключ записи.

## Примеры

**Пример.** Код вызывает готовый валидатор длины напрямую и через проверку поля:

```php
<?php
use Bitrix\Main\ORM\Data\AddResult;
use Bitrix\Main\ORM\Fields\StringField;
use Bitrix\Main\ORM\Fields\Validators\LengthValidator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = new StringField('DEMO_CODE');
$validator = new LengthValidator(3, 10);

var_dump($validator->validate('abcd', null, [], $field));
echo $validator->validate('ab', null, [], $field), "\n";

$checkedField = (new StringField('DEMO_CODE'))->addValidator(new LengthValidator(3, 10));
$result = new AddResult();

$checkedField->validateValue('ab', null, [], $result);

echo $result->getErrorMessages()[0];
```

Код выведет:

```text
bool(true)
Значение поля "DEMO_CODE" недостаточно длинное. Минимальная длина: 3.
Значение поля "DEMO_CODE" недостаточно длинное. Минимальная длина: 3.
```

## Смотрите также

- [Validator](../validator/index.md)
- [Field::validateValue](../../field/validate-value.md)
- [FieldError](../../field-error/index.md)
- [LengthValidator](../length-validator/index.md)
