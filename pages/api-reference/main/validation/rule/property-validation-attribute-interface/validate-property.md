---
title: Проверить значение свойства PropertyValidationAttributeInterface::validateProperty
description: Метод PropertyValidationAttributeInterface::validateProperty проверяет значение свойства или параметра, над которым стоит атрибут, и возвращает ValidationResult.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `PropertyValidationAttributeInterface::validateProperty` проверяет значение свойства или параметра, над которым стоит атрибут. Сервис [ValidationService](../../validation-service/index.md) сам вызывает метод при проверке объекта или параметра действия.

Сигнатура метода в интерфейсе `Bitrix\Main\Validation\Rule\PropertyValidationAttributeInterface`:

```php
public function validateProperty(mixed $propertyValue): ValidationResult;
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| propertyValue\* | `mixed` | Задает значение свойства или параметра. Сервис передает значение как есть, в том числе `null` |

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\Validation\ValidationResult` — наследник [Result](../../../result/index.md). Если значение прошло проверку, результат не содержит ошибок.

## Особенности

- Сервис вызывает метод только для инициализированного свойства. Для неинициализированного свойства с типом без `null` сервис сам добавляет ошибку и атрибуты не вызывает.
- Сервис создает новый объект атрибута при каждой проверке. Не храните в объекте атрибута состояние между проверками.
- Если сервису передали группу проверки, он вызывает метод только у атрибутов этой группы. Подробнее — в разделе [Как сервис выбирает атрибуты по группе](../../group/validation-group/index.md#attributes).
- Сервис добавляет имя свойства в начало кода каждой ошибки [ValidationError](../../validation-error/index.md). Сервис не меняет код ошибки другого класса, например `Bitrix\Main\Error`.
- Если вызвать метод напрямую, путь к свойству в коде ошибки не появится. Код останется таким, каким его задал атрибут.

## Примеры

**Пример.** Код вызывает атрибут ядра `Length` напрямую, без сервиса, и проверяет две строки:

```php
<?php
use Bitrix\Main\Validation\Rule\Length;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$attribute = new Length(max: 3);

var_dump($attribute->validateProperty('kg')->isSuccess());

$error = $attribute->validateProperty('kilogram')->getErrors()[0];
var_dump($error->getCode());
echo $error->getMessage();
```

Код выведет:

```text
bool(true)
int(0)
Длина строки должна быть не больше, чем 3 знака
```

Код ошибки равен `0`, потому что путь к свойству добавляет только сервис.

## Смотрите также

- [ValidationService::validate](../../validation-service/validate.md)
- [ValidationService::validateParameter](../../validation-service/validate-parameter.md)
- [AbstractPropertyValidationAttribute::validateProperty](../abstract-property-validation-attribute/validate-property.md)
