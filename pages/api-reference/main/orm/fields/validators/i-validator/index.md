---
title: IValidator — контракт валидатора поля ORM
description: Интерфейс Bitrix\Main\ORM\Fields\Validators\IValidator задает единственный метод, которым валидатор проверяет значение поля ORM.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\ORM\Fields\Validators`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс `IValidator` описывает валидатор поля ORM: объект, который получает значение и говорит, подходит оно или нет. Через этот интерфейс ядро вызывает проверку значения перед записью.

К интерфейсу приходят, когда пишут свой валидатор или когда нужно понять, что получает проверка и что она возвращает. Готовые валидаторы наследуют абстрактный [Validator](../validator/index.md), а он реализует этот интерфейс.

## Методы интерфейса

| Метод | Описание | С версии |
| --- | --- | --- |
| [validate](validate.md) | Проверяет значение поля | |

## Реализации

Интерфейс реализует абстрактный класс [Validator](../validator/index.md). Через него интерфейс реализуют готовые валидаторы: `BooleanValidator`, `DateValidator`, `EnumValidator`, `ForeignValidator`, [LengthValidator](../length-validator/index.md), `RangeValidator`, `RegExpValidator`, `UniqueValidator`.

Метод `validate` класс [Validator](../validator/index.md) не реализует: его пишет наследник.

Реализовать только `IValidator` недостаточно, чтобы подключить валидатор методом `addValidator`: метод `Field::appendValidator` пропускает наследников `Validator` и callable. Такой класс подключают функцией `[$validator, 'validate']` или наследуют от [Validator](../validator/index.md). Подробнее — в разделе «Особенности» страницы [Validator](../validator/index.md).

## Смотрите также

- [Validator](../validator/index.md)
- [Field::validateValue](../../field/validate-value.md)
- [FieldError](../../field-error/index.md)
