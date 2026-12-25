---
title: Проверить объект ValidationService::validate
description: Метод ValidationService::validate проверяет объект по атрибутам свойств и класса и возвращает ValidationResult с ошибками.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ValidationService::validate` проверяет объект по атрибутам валидации у его свойств и класса. Порядок проверки описан в разделе [Как сервис обходит объект](index.md#traversal).

Сигнатура метода в классе `Bitrix\Main\Validation\ValidationService`:

```php
public function validate(object $object, mixed $group = null): ValidationResult
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

#|
|| Параметр | Тип | Описание ||
|| object\* | `object` | Задает объект, который нужно проверить ||
|| group | `mixed` | Задает [группу проверки](index.md#groups). Допустимые значения:

- `null`, тогда метод проверяет все атрибуты,
- строка с именем группы,
- элемент перечисления `enum`,
- объект `Stringable`,
- объект [Bitrix\Main\Validation\Group\ValidationGroup](../group/validation-group/index.md).

По умолчанию — `null` ||
|#

Строка, элемент перечисления со значением и объект `Stringable` обозначают одну группу, если их строковые значения совпадают. Элемент перечисления без значения совпадает только с самим собой.

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\Validation\ValidationResult`. Если ошибок нет, метод `isSuccess` возвращает `true`. Метод [getErrors](../../result/get-errors.md) возвращает ошибки. Код ошибки содержит [путь к свойству](index.md#codes).

## Исключения

#|
|| Исключение | Когда возникает ||
|| `Bitrix\Main\ArgumentException` | Возникает в четырех случаях:

- `group` имеет недопустимый тип, например число или массив,
- свойство с атрибутом `Validatable` содержит не объект и не `null`,
- свойство с атрибутом `Validatable(iterable: true)` содержит не `null` и не набор значений, который можно обойти в цикле,
- один из элементов набора с атрибутом `Validatable(iterable: true)` — не объект.

||
|#

Сами атрибуты тоже могут выбрасывать исключения.

## Особенности

- Если несколько атрибутов одного свойства нашли ошибки, ошибка следующего атрибута заменяет ошибку предыдущего. Например, для пустой строки с атрибутами `NotEmpty` и `Length(min: 3)` в результате останется только ошибка `Length`. После исправления значения проверяйте объект снова.
- Если предыдущий атрибут нашел больше ошибок, чем следующий, лишние ошибки предыдущего остаются в результате. Так бывает с атрибутами `Validatable` и `Range`.
- Метод проверяет `null` в инициализированном свойстве как обычное значение. Атрибут `Validatable` пропускает `null`. Атрибут `InArray` пропускает `null`, если значение есть в списке допустимых или равно элементу списка при нестрогом сравнении. Остальные готовые атрибуты возвращают ошибку.
- Метод не отслеживает циклические ссылки. Если объекты с атрибутом `Validatable` ссылаются друг на друга, рекурсия не остановится и PHP завершится аварийно.

## Примеры

**Пример.** Атрибут `PositiveNumber` у свойства `id` относится к группе `update`. Код проверяет один объект с группами `create` и `update`:

```php
<?php
use Bitrix\Main\DI\ServiceLocator;
use Bitrix\Main\Validation\Rule\NotEmpty;
use Bitrix\Main\Validation\Rule\PositiveNumber;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUnit
{
    public function __construct(
        #[PositiveNumber(groups: ['update'])]
        public readonly int $id,
        #[NotEmpty]
        public readonly string $code,
    )
    {
    }
}

$validationService = ServiceLocator::getInstance()->get('main.validation.service');
$unit = new DemoUnit(0, 'kg');

var_dump($validationService->validate($unit, 'create')->isSuccess());

$result = $validationService->validate($unit, 'update');
var_dump($result->isSuccess());
echo $result->getErrors()[0]->getCode();
```

Код выведет:

```text
bool(true)
bool(false)
id
```

## Смотрите также

- [ValidationService::validateParameter](validate-parameter.md)
- [Result::getErrors](../../result/get-errors.md)
- [Валидация](../../../../framework/validation.md)
