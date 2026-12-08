---
title: Result — результат операции ORM
description: Класс Bitrix\Main\ORM\Data\Result — базовый результат операций ORM. Хранит ошибки, данные и объект ORM записи, предупреждает о непрочитанных ошибках.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\ORM\Data`

**Модуль:** `main` — подключать отдельно не нужно

**Доступно с версии:** 12.0.7

{% endnote %}

## Когда использовать

Класс `Result` — родитель результатов операций ORM. Методы `DataManager::add`, `update` и `delete` возвращают его наследников [AddResult](../add-result/index.md), [UpdateResult](../update-result/index.md) и `DeleteResult`. Код, который вызвал операцию, проверяет успех методом [isSuccess](../../../result/is-success.md) и читает ошибки методами родителя [Bitrix\Main\Result](../../../result/index.md).

В отличие от родителя, результат ORM хранит объект ORM записи и следит, прочитал ли код ошибки. Ошибки результата — объекты `Bitrix\Main\ORM\EntityError` и [FieldError](../../fields/field-error/index.md). Ошибка `FieldError` хранит еще и поле, к которому относится.

Старое имя класса `Bitrix\Main\Entity\Result` работает как псевдоним.

Подробнее — в статье [Операции с сущностями и события](../../../../../orm/entity-operations.md).

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [getObject](get-object.md) | Возвращает объект ORM записи | |
| [setObject](set-object.md) | Сохраняет объект ORM записи в результат | |

## Наследование

Класс наследует [Bitrix\Main\Result](../../../result/index.md).

### Реализация методов базового класса

| Метод | Особенность реализации |
| --- | --- |
| [isSuccess($internalCall = false)](../../../result/is-success.md) | Отмечает, что код прочитал ошибки. С аргументом `true` отметку не ставит. С этим аргументом метод вызывает ядро ORM |
| [getErrors](../../../result/get-errors.md) | Отмечает, что код прочитал ошибки. Возвращает объекты `EntityError` и `FieldError` |
| [getErrorMessages](../../../result/get-error-messages.md) | Отмечает, что код прочитал ошибки |

Если у результата есть ошибки, а код не вызвал ни один из этих трех методов, деструктор выдает предупреждение PHP `E_USER_WARNING` с текстами ошибок через `; `. Методы [getError](../../../result/get-error.md), [getErrorCollection](../../../result/get-error-collection.md) и вызов `isSuccess(true)` отметку не ставят. Метод `save` объекта ORM сам вызывает `isSuccess`, поэтому для его результата предупреждение не появляется. Чтобы проверить ошибки, после `save` вызовите `isSuccess` или `getErrors`.

### Унаследованные методы

Методы [addError](../../../result/add-error.md), [addErrors](../../../result/add-errors.md), [getError](../../../result/get-error.md), [getErrorCollection](../../../result/get-error-collection.md), [setData](../../../result/set-data.md) и [getData](../../../result/get-data.md) работают как в классе [Bitrix\Main\Result](../../../result/index.md).

## Наследники

| Класс | Собственные методы |
| --- | --- |
| [AddResult](../add-result/index.md) | `getId`, `setId`, `getPrimary`, `setPrimary` |
| [Bitrix\Main\ORM\Data\UpdateResult](../update-result/index.md) | `getAffectedRowsCount`, `setAffectedRowsCount`, `getId`, `getPrimary`, `setPrimary` |
| `Bitrix\Main\ORM\Data\DeleteResult` | |

## Смотрите также

- [DataManager::add](../data-manager/add.md)
- [FieldError](../../fields/field-error/index.md)
- [Результаты и ошибки](../../../../../framework/results-and-errors.md)
