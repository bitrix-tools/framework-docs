---
title: Получить группы атрибута ValidateByGroupInterface::getGroups
description: Метод ValidateByGroupInterface::getGroups возвращает группы проверки, в которых действует атрибут проверки. Пустой массив означает все группы.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ValidateByGroupInterface::getGroups` возвращает группы проверки, в которых действует атрибут. Сервис [ValidationService](../../validation-service/index.md) вызывает метод, когда проверяет объект с группой.

Сигнатура метода в интерфейсе `Bitrix\Main\Validation\Rule\ValidateByGroupInterface`:

```php
public function getGroups(): array;
```

## Возвращаемое значение

Метод возвращает массив групп. Пустой массив означает, что атрибут действует во всех группах.

Элемент массива — одно из значений:

- строка с именем группы,
- элемент перечисления `enum`,
- объект `Stringable`,
- объект [ValidationGroup](../../group/validation-group/index.md).

Сервис сравнивает каждую группу с группой проверки по правилам метода [ValidationGroup::isEquals](../../group/validation-group/is-equals.md). Строка и элемент перечисления со значением совпадают, если совпадают их строковые значения.

## Особенности

- Сервис не вызывает метод, если код вызвал метод [validate](../../validation-service/validate.md) без группы.
- Если элемент массива другого типа, например число, сервис выбрасывает `Bitrix\Main\ArgumentException` с текстом `Invalid validation group value type`. Проверка объекта прерывается.
- Атрибуты ядра возвращают массив из параметра конструктора `groups` без изменений.
- При проверке с группой сервис создает объект атрибута дважды: один объект для вызова `getGroups`, другой — для проверки. Сервис создает объект атрибута свойства, даже если атрибут не входит в группу проверки. Не рассчитывайте, что конструктор атрибута выполнится один раз.

## Примеры

**Пример.** Атрибут `NotEmpty` у свойства `code` относится к группе — элементу перечисления `DemoUnitScenario::Update`. Код проверяет пустой код с группой из перечисления и со строкой `update`:

```php
<?php
use Bitrix\Main\DI\ServiceLocator;
use Bitrix\Main\Validation\Rule\NotEmpty;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

enum DemoUnitScenario: string
{
    case Create = 'create';
    case Update = 'update';
}

final class DemoUnit
{
    public function __construct(
        #[NotEmpty(groups: [DemoUnitScenario::Update])]
        public readonly string $code,
    )
    {
    }
}

$attribute = new NotEmpty(groups: [DemoUnitScenario::Update]);
var_dump($attribute->getGroups() === [DemoUnitScenario::Update]);

$validationService = ServiceLocator::getInstance()->get('main.validation.service');
$unit = new DemoUnit('');

var_dump($validationService->validate($unit, DemoUnitScenario::Create)->isSuccess());
var_dump($validationService->validate($unit, DemoUnitScenario::Update)->isSuccess());
var_dump($validationService->validate($unit, 'update')->isSuccess());
```

Код выведет:

```text
bool(true)
bool(true)
bool(false)
bool(false)
```

С группой `Create` атрибут не действует. Группа `Update` и строка `update` совпали с группой атрибута, и сервис нашел ошибку.

## Смотрите также

- [ValidationGroup](../../group/validation-group/index.md)
- [ValidationService::validate](../../validation-service/validate.md)
- [Группы валидации](../../../../../framework/validation.md#groups)
