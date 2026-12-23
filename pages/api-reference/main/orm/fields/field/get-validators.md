---
title: Получить валидаторы поля Field::getValidators
description: Метод Field::getValidators возвращает список валидаторов поля. При первом вызове метод собирает список из callback параметров конструктора и добавленных валидаторов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Field::getValidators` возвращает список валидаторов поля. При первом вызове метод собирает список, дальше возвращает готовый.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Field`:

```php
public function getValidators()
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

Метод не принимает параметров.

## Возвращаемое значение

Метод возвращает массив объектов [`Bitrix\Main\ORM\Fields\Validators\Validator`](../validators/validator/index.md) и callable.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\SystemException` | Callback из параметра `validation` вернул не массив. Текст исключения — `Validation for … field of … entity should return array of validators` |
| `Bitrix\Main\SystemException` | В список попал элемент, который не является валидатором и не вызывается как callable. Текст и условие описаны на странице [Field::addValidator](add-validator.md) |

## Особенности

- Список собирается один раз. Первый вызов сначала вызывает callback из параметра `validation` и добавляет результат, затем добавляет отложенные элементы из [addValidator](add-validator.md).
- Элементы из callback проходят ту же проверку типа, что и добавленные через [addValidator](add-validator.md).
- Порядок элементов в массиве совпадает с порядком добавления. Метод [validateValue](validate-value.md) обходит массив в этом порядке.

## Примеры

**Пример.** Код добавляет два валидатора и выводит их число и класс первого:

```php
<?php
use Bitrix\Main\ORM\Fields\StringField;
use Bitrix\Main\ORM\Fields\Validators\LengthValidator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = (new StringField('DEMO_CODE'))
    ->addValidator(new LengthValidator(3, 10))
    ->addValidator(function ($value) {
        return true;
    });

$validators = $field->getValidators();

echo count($validators) . "\n";
echo get_class($validators[0]);
```

Код выведет:

```text
2
Bitrix\Main\ORM\Fields\Validators\LengthValidator
```

## Смотрите также

- [Field::addValidator](add-validator.md)
- [Field::validateValue](validate-value.md)
- [LengthValidator](../validators/length-validator/index.md)
