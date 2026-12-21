---
title: ValidationGroup — группа проверки
description: Класс Bitrix\Main\Validation\Group\ValidationGroup хранит группу проверки — строку, элемент перечисления или объект Stringable — и сравнивает группы по строковому значению.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Validation\Group`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `ValidationGroup` — значение [группы проверки](../../validation-service/index.md#groups). Сервис [ValidationService](../../validation-service/index.md) создает объект `ValidationGroup` из группы во втором аргументе метода [validate](../../validation-service/validate.md) и из каждой группы атрибута, а потом сравнивает их.

Код приложения обычно передает группу в метод `validate` строкой или элементом перечисления. Сервис сам создаст объект `ValidationGroup`. Создайте объект сами, если ваш код принимает группу и передает ее дальше или сравнивает группы по тем же правилам, что и сервис.

Для этого вызовите статический метод [create](create.md). Конструктор класса публичный, но не проверяет значение так строго, как метод `create`.

Класс финальный (`final`) — наследовать его нельзя.

**Пример.** Код создает группы из строки и из элемента перечисления и сравнивает их:

```php
<?php
use Bitrix\Main\Validation\Group\ValidationGroup;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

enum DemoUnitGroup: string
{
    case Create = 'create';
    case Update = 'update';
}

$group = ValidationGroup::create(DemoUnitGroup::Update);

var_dump($group->isEquals(ValidationGroup::create('update')));
var_dump($group->isEquals(ValidationGroup::create('create')));
```

Код выведет:

```text
bool(true)
bool(false)
```

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [create](create.md) | Создает группу из строки, элемента перечисления или объекта `Stringable` | |
| [isNull](is-null.md) | Проверяет, пустая ли группа | |
| [isEquals](is-equals.md) | Сравнивает группу с другой группой | |

## Как сервис выбирает атрибуты по группе {#attributes}

Сервис проверяет атрибут в таком порядке:

1. Если группа вызова пустая, то есть метод [isNull](is-null.md) вернул `true`, сервис применяет атрибут.
2. Если атрибут не реализует интерфейс [Bitrix\Main\Validation\Rule\ValidateByGroupInterface](../../rule/validate-by-group-interface/index.md), сервис применяет атрибут.
3. Если метод `getGroups` атрибута вернул пустой массив, сервис применяет атрибут.
4. Иначе сервис создает `ValidationGroup` из каждой группы атрибута методом [create](create.md) и сравнивает с группой вызова методом [isEquals](is-equals.md). Сервис применяет атрибут, если совпала хотя бы одна группа. Если группа атрибута не строка, не элемент перечисления и не объект `Stringable`, например число, метод `create` выбрасывает `Bitrix\Main\ArgumentException`. Проверка `validate` прерывается.

Атрибуты ядра с параметром `groups`, например `NotEmpty`, `Length`, `PositiveNumber` и `AtLeastOnePropertyNotEmpty`, реализуют интерфейс `ValidateByGroupInterface`. Как сделать свой атрибут с группами — в разделе [Группы валидации](../../../../../framework/validation.md#groups) статьи о валидации.

Метод [validateParameter](../../validation-service/validate-parameter.md) проверяет значение без группы. Он передает пустую группу, и сервис применяет все атрибуты.

## Смотрите также

- [ValidationService](../../validation-service/index.md)
- [ValidationService::validate](../../validation-service/validate.md)
- [Валидация](../../../../../framework/validation.md)
