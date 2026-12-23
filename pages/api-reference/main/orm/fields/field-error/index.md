---
title: FieldError — ошибка поля ORM
description: Класс Bitrix\Main\ORM\Fields\FieldError — ошибка проверки, привязанная к полю ORM. Хранит код, текст и объект поля. Коды BX_EMPTY_REQUIRED и BX_INVALID_VALUE заданы константами.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\ORM\Fields`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Объекты `FieldError` попадают в результат [AddResult](../../data/add-result/index.md) и `UpdateResult`, если значение поля не прошло проверку. Ошибка хранит код и текст, как [Error](../../../error/index.md), и объект поля, к которому относится. Поле возвращает метод [getField](get-field.md).

Не все ошибки результата ORM относятся к полю. Ошибки без поля — объекты `Bitrix\Main\ORM\EntityError`, у них метода `getField` нет. Перед вызовом `getField` проверьте тип ошибки через `instanceof FieldError`.

Код приложения создает свою ошибку поля в валидаторе или в обработчике событий `OnBeforeAdd` и `OnBeforeUpdate`. Пример с обработчиком — в статье [Операции с сущностями и события](../../../../../orm/entity-operations.md).

Старое имя класса `Bitrix\Main\Entity\FieldError` работает как псевдоним.

## Коды ошибок

| Константа | Значение | Когда ядро создает ошибку |
| --- | --- | --- |
| `FieldError::EMPTY_REQUIRED` | `BX_EMPTY_REQUIRED` | Обязательное поле не заполнено. Ошибку добавляет `DataManager::checkFields` при `add` и `update` |
| `FieldError::INVALID_VALUE` | `BX_INVALID_VALUE` | Валидатор поля вернул не `true` и не объект `EntityError` — обычно текст ошибки, например [LengthValidator](../validators/length-validator/index.md) при неподходящей длине. Если валидатор вернул свой объект `EntityError` или `FieldError`, ядро добавляет его без изменений |

Валидатор `ForeignValidator` создает `FieldError` с кодом `BX_FOREIGN_NOT_EXISTS` из своей константы `ForeignValidator::NOT_EXISTS`.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [getField](get-field.md) | Возвращает поле, к которому относится ошибка | |

## Наследование

Класс наследует `Bitrix\Main\ORM\EntityError`, тот — [Bitrix\Main\Error](../../../error/index.md).

### Реализация методов базового класса

| Метод | Особенность реализации |
| --- | --- |
| `__construct(Field $field, $message, $code = 'BX_ERROR')` | Первым параметром принимает объект поля [`Bitrix\Main\ORM\Fields\Field`](../field/index.md). Код по умолчанию — `BX_ERROR`, а не `0`. Дополнительные данные не принимает, поэтому [getCustomData](../../../error/get-custom-data.md) возвращает `null` |

### Унаследованные методы

Методы [getCode](../../../error/get-code.md), [getMessage](../../../error/get-message.md), [getLocalizableMessage](../../../error/get-localizable-message.md), [getCustomData](../../../error/get-custom-data.md) и [jsonSerialize](../../../error/json-serialize.md) работают как в классе [Error](../../../error/index.md).

## Смотрите также

- [AddResult](../../data/add-result/index.md)
- [ORM\Data\Result](../../data/result/index.md)
- [DataManager::checkFields](../../data/data-manager/check-fields.md)
- [Операции с сущностями и события](../../../../../orm/entity-operations.md)
