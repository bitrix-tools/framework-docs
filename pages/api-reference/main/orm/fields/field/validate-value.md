---
title: Проверить значение поля Field::validateValue
description: Метод Field::validateValue прогоняет значение по валидаторам поля и записывает ошибки в переданный Result. Значение SqlExpression метод не проверяет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Field::validateValue` проверяет значение поля валидаторами и записывает найденные ошибки в результат. Метод вызывают методы `DataManager`, которые проверяют данные перед записью.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Field`:

```php
public function validateValue($value, $primary, $row, Result $result)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `mixed` | Проверяемое значение |
| primary\* | `mixed` | Первичный ключ записи, передается валидатору |
| row\* | `array` | Строка данных записи, передается валидатору |
| result\* | `Bitrix\Main\ORM\Data\Result` | Результат, в который записываются ошибки |

Сигнатура PHP не объявляет типы `value`, `primary` и `row`.

## Возвращаемое значение

Метод возвращает тот же объект результата, который получил в параметре `result`.

## Особенности

- Значение типа `Bitrix\Main\DB\SqlExpression` метод не проверяет и сразу возвращает результат.
- Валидатор-объект метод вызывает через `validate($value, $primary, $row, $this)`. Callable получает те же аргументы.
- Если валидатор вернул не `true`, объект `EntityError` добавляется в результат как есть. Любой другой результат оборачивается в [FieldError](../field-error/index.md) с кодом `INVALID_VALUE`.
- Метод обходит все валидаторы и не останавливается на первой ошибке.

## Примеры

**Пример.** Код проверяет короткое значение и выражение `SqlExpression`:

```php
<?php
use Bitrix\Main\DB\SqlExpression;
use Bitrix\Main\ORM\Data\AddResult;
use Bitrix\Main\ORM\Fields\StringField;
use Bitrix\Main\ORM\Fields\Validators\LengthValidator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = (new StringField('DEMO_CODE'))->addValidator(new LengthValidator(3, 10));

$result = new AddResult();
$field->validateValue('ab', null, [], $result);

var_dump($result->isSuccess());
echo $result->getErrorMessages()[0] . "\n";

$expressionResult = new AddResult();
$field->validateValue(new SqlExpression('NOW()'), null, [], $expressionResult);

var_dump($expressionResult->isSuccess());
```

Код выведет:

```text
bool(false)
Значение поля "DEMO_CODE" недостаточно длинное. Минимальная длина: 3.
bool(true)
```

## Смотрите также

- [Field::getValidators](get-validators.md)
- [Field::addValidator](add-validator.md)
- [FieldError](../field-error/index.md)
- [LengthValidator](../validators/length-validator/index.md)
