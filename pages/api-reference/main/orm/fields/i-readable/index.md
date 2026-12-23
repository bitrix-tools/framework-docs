---
title: IReadable — контракт поля, которое участвует в выборке
description: Интерфейс Bitrix\Main\ORM\Fields\IReadable задает три операции поля ORM — приведение значения к типу поля, чтение значения из базы данных и запись значения в SQL-фрагмент.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\ORM\Fields`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс `IReadable` реализуют поля ORM, которые участвуют в выборке. Через этот интерфейс ядро выполняет три операции над значением поля.

К интерфейсу приходят, когда пишут собственный тип поля или когда код приводит значение готового поля вручную. Скалярное поле наследует [ScalarField](../scalar-field/index.md), выражение реализует интерфейс напрямую, как [ExpressionField](../expression-field/index.md).

## Методы интерфейса

| Метод | Описание | С версии |
| --- | --- | --- |
| [cast](cast.md) | Приводит значение к типу поля | |
| [convertValueFromDb](convert-value-from-db.md) | Преобразует значение из базы данных в значение PHP | |
| [convertValueToDb](convert-value-to-db.md) | Возвращает значение в виде фрагмента SQL | |

## Реализации

[ExpressionField](../expression-field/index.md) реализует `IReadable` напрямую. Скалярные поля реализуют интерфейс через `IStorable`, который расширяет `IReadable`. Базовый класс [ScalarField](../scalar-field/index.md) объявляет `implements IStorable`, а сами методы объявляют его наследники.

| Класс | Объявленные методы |
| --- | --- |
| [ArrayField](../array-field/index.md) | `cast`, `convertValueFromDb`, `convertValueToDb` |
| `BooleanField` | `cast`, `convertValueFromDb`, `convertValueToDb` |
| `DateField` | `cast`, `convertValueFromDb`, `convertValueToDb` |
| [DatetimeField](../datetime-field/index.md) | `cast`, `convertValueFromDb`, `convertValueToDb` |
| [EnumField](../enum-field/index.md) | `cast`, `convertValueFromDb`, `convertValueToDb` |
| [ExpressionField](../expression-field/index.md) | `cast`, `convertValueFromDb`, `convertValueToDb` |
| `FloatField` | `cast`, `convertValueFromDb`, `convertValueToDb` |
| `IntegerField` | `cast`, `convertValueFromDb`, `convertValueToDb` |
| `JsonField` | `cast`, `convertValueFromDb`, `convertValueToDb` |
| [`ObjectField`](../object-field/index.md) | `cast`, `convertValueFromDb`, `convertValueToDb` |
| `StringField` | `cast`, `convertValueFromDb`, `convertValueToDb` |
| `TextField` | `convertValueFromDb`, `convertValueToDb` |
| `UserTypeField` | `cast`, `convertValueToDb` |

## Смотрите также

- [ExpressionField](../expression-field/index.md)
- [ScalarField](../scalar-field/index.md)
