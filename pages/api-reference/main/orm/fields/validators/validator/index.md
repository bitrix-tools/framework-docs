---
title: Validator — базовый класс валидаторов ORM
description: Абстрактный класс Bitrix\Main\ORM\Fields\Validators\Validator хранит текст ошибки и подставляет в него значение, имя и заголовок поля.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\ORM\Fields\Validators`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Validator` — основа готовых валидаторов ORM и собственных проверок поля. От него наследуют, когда пишут свой валидатор: класс берет на себя текст ошибки и подстановку в него значения, имени и заголовка поля.

Готовые валидаторы проверяют длину, диапазон, регулярное выражение и другие условия. Свой валидатор наследуют от `Validator`, а не только от интерфейса [IValidator](../i-validator/index.md): метод [Field::addValidator](../../field/add-validator.md) принимает наследников `Validator` или функцию.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [validate](../i-validator/validate.md) | Проверяет значение поля. Метод объявлен в интерфейсе `IValidator`, класс его не реализует | |

## Конструктор

Конструктор принимает свой текст ошибки:

```php
public function __construct($errorPhrase = null)
```

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| errorPhrase | `string`, `null` | Текст ошибки. По умолчанию — `null`, тогда валидатор берет языковую фразу |

Сигнатура PHP не объявляет тип `errorPhrase`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentTypeException` | Параметр `errorPhrase` передан и это не строка |

## Текст ошибки

Защищенный метод `getErrorMessage` собирает текст ошибки для тех, кто пишет свой валидатор:

```php
protected function getErrorMessage($value, ORM\Fields\Field $field, $errorPhrase = null, $additionalTemplates = null)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `mixed` | Значение поля, подставляется вместо `#VALUE#` |
| field\* | `Bitrix\Main\ORM\Fields\Field` | Поле, из которого метод берет имя и заголовок |
| errorPhrase | `string`, `null` | Текст ошибки. По умолчанию — `null`, тогда валидатор берет текст из конструктора или языковую фразу |
| additionalTemplates | `array`, `null` | Дополнительные замены вида `шаблон => значение` |

Метод возвращает строку с подставленными значениями. Он заменяет `#VALUE#`, `#FIELD_NAME#`, `#FIELD_TITLE#` и шаблоны из параметра `additionalTemplates`.

Порядок выбора текста: текст из параметра `errorPhrase`, затем текст из конструктора, затем языковая фраза с кодом `MAIN_ENTITY_VALIDATOR`. Языковая фраза — `Неправильное значение для "#FIELD_TITLE#"`.

## Как написать свой валидатор

Наследник реализует метод `validate` и возвращает `true`, если значение подходит, или текст ошибки. Текст удобно собирать методом `getErrorMessage`:

```php
class DemoValidator extends Validator
{
    public function validate($value, $primary, array $row, Field $field)
    {
        if ($value === 'bad')
        {
            return $this->getErrorMessage($value, $field, null, ['#HINT#' => 'demo hint']);
        }

        return true;
    }
}
```

Валидатор подключают к полю методом [addValidator](../../field/add-validator.md). Ядро вызывает его из [Field::validateValue](../../field/validate-value.md).

## Наследники

Класс наследуют готовые валидаторы: `BooleanValidator`, `DateValidator`, `EnumValidator`, `ForeignValidator`, [LengthValidator](../length-validator/index.md), `RangeValidator`, `RegExpValidator`, `UniqueValidator`.

## Наследование

Класс реализует интерфейс [IValidator](../i-validator/index.md). Метод `validate` объявлен в интерфейсе, `Validator` его не реализует: это делают наследники.

## Особенности

- Реализовать только `IValidator` недостаточно, чтобы подключить валидатор через `addValidator`: метод `Field::appendValidator` пропускает наследников `Validator` и callable, остальные дают `Bitrix\Main\SystemException`. Такой класс подключают функцией `[$validator, 'validate']` или наследуют от `Validator`.
- Текст языковой фразы класс загружает при загрузке файла: `Loc::loadMessages` вызывается в начале файла класса.
- Конструктор наследника может менять сигнатуру: [LengthValidator](../length-validator/index.md) принимает минимальную и максимальную длину и массив текстов ошибок.

## Примеры

**Пример.** Код создает свой валидатор с текстом ошибки и проверяет им значение поля:

```php
<?php
use Bitrix\Main\ORM\Data\AddResult;
use Bitrix\Main\ORM\Fields\Field;
use Bitrix\Main\ORM\Fields\StringField;
use Bitrix\Main\ORM\Fields\Validators\Validator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoValidator extends Validator
{
    public function validate($value, $primary, array $row, Field $field)
    {
        if ($value === 'bad')
        {
            return $this->getErrorMessage($value, $field);
        }

        return true;
    }
}

$field = (new StringField('DEMO_CODE'))->addValidator(new DemoValidator());
$result = new AddResult();

$field->validateValue('bad', null, [], $result);

echo $result->getErrorMessages()[0];
```

Код выведет `Неправильное значение для "DEMO_CODE"`.

## Смотрите также

- [IValidator](../i-validator/index.md)
- [LengthValidator](../length-validator/index.md)
- [Field::addValidator](../../field/add-validator.md)
- [Field::validateValue](../../field/validate-value.md)
