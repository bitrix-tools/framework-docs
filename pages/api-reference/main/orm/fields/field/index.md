---
title: Field — базовый класс полей ORM
description: Абстрактный класс Bitrix\Main\ORM\Fields\Field задает общий контракт полей ORM — имя, сущность, заголовок, параметры, валидаторы, модификаторы выборки и сохранения, соединение.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\ORM\Fields`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Класс `Field` — абстрактный родитель всех полей ORM. Наследники описывают конкретный вид поля: поле с колонкой в таблице, вычисляемое выражение, связь между сущностями, поле пользовательского типа. Объект `Field` напрямую не создают.

Методы класса вызывают у поля готовой сущности, например у поля таблицы пользователей `\Bitrix\Main\UserTable`, или у поля класса-наследника, созданного в `getMap`.

## Когда использовать

Класс нужен в двух случаях. Первый — свой тип поля, когда наследник реализует `getTypeMask` и при необходимости переопределяет `postInitialize`. Второй — чтение общих свойств поля в коде ORM: имени, заголовка, параметров, валидаторов, модификаторов и соединения.

Поле сущности получают методом `Entity::getField`, например `UserTable::getEntity()->getField('LOGIN')`. Методы `configure*` и `add*` возвращают объект поля, поэтому настройки записывают цепочкой. Методы `set*` без возврата объекта в цепочку не ставят.

**Пример.** Код читает поле `LOGIN` таблицы пользователей и выводит его имя, заголовок и маску типа:

```php
<?php
use Bitrix\Main\UserTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = UserTable::getEntity()->getField('LOGIN');

echo $field->getName() . "\n";
echo $field->getTitle() . "\n";
echo $field->getTypeMask();
```

Код выведет:

```text
LOGIN
Логин
1
```

Заголовок берется из языковой фразы `MAIN_USER_ENTITY_LOGIN_FIELD`. Если фразы нет, метод [getTitle](get-title.md) возвращает имя поля.

## Методы класса

### Привязка к сущности и соединение

| Метод | Описание | С версии |
| --- | --- | --- |
| [setEntity](set-entity.md) | Привязывает поле к сущности | |
| [resetEntity](reset-entity.md) | Сбрасывает привязку к сущности | |
| [getEntity](get-entity.md) | Возвращает сущность поля | |
| [setParentField](set-parent-field.md) | Задает родительское поле | |
| [getParentField](get-parent-field.md) | Возвращает родительское поле | |
| [setConnection](set-connection.md) | Задает соединение поля | |
| [getConnection](get-connection.md) | Возвращает соединение поля | |

### Имя, заголовок и языковой код

| Метод | Описание | С версии |
| --- | --- | --- |
| [getName](get-name.md) | Возвращает имя поля | |
| [setName](set-name.md) | Задает имя поля | |
| [configureTitle](configure-title.md) | Задает заголовок поля | |
| [getTitle](get-title.md) | Возвращает заголовок поля | |
| [getLangCode](get-lang-code.md) | Возвращает код языковой фразы заголовка | |

### Параметры поля

| Метод | Описание | С версии |
| --- | --- | --- |
| [setParameter](set-parameter.md) | Записывает параметр поля | |
| [getParameter](get-parameter.md) | Возвращает параметр поля | |
| [hasParameter](has-parameter.md) | Проверяет, задан ли параметр поля | |

### Тип поля

| Метод | Описание | С версии |
| --- | --- | --- |
| [getTypeMask](get-type-mask.md) | Возвращает маску типа поля | |

### Валидаторы

| Метод | Описание | С версии |
| --- | --- | --- |
| [getValidators](get-validators.md) | Возвращает список валидаторов | |
| [addValidator](add-validator.md) | Добавляет валидатор | |
| [validateValue](validate-value.md) | Проверяет значение поля и записывает ошибки в результат | |

### Модификаторы выборки и сохранения

| Метод | Описание | С версии |
| --- | --- | --- |
| [getFetchDataModifiers](get-fetch-data-modifiers.md) | Возвращает модификаторы значения при выборке | |
| [addFetchDataModifier](add-fetch-data-modifier.md) | Добавляет модификатор значения при выборке | |
| [getSaveDataModifiers](get-save-data-modifiers.md) | Возвращает модификаторы значения перед сохранением | |
| [addSaveDataModifier](add-save-data-modifier.md) | Добавляет модификатор значения перед сохранением | |
| [modifyValueBeforeSave](modify-value-before-save.md) | Прогоняет значение по модификаторам сохранения | |

### Сериализация значения

| Метод | Описание | С версии |
| --- | --- | --- |
| [isSerialized](is-serialized.md) | Проверяет, включена ли сериализация значения | |
| [setSerialized](set-serialized.md) | Включает сериализацию значения | |
| [serialize](serialize.md) | Сериализует значение | |
| [unserialize](unserialize.md) | Восстанавливает значение из строки | |

### Служебные методы

| Метод | Описание | С версии |
| --- | --- | --- |
| [postInitialize](post-initialize.md) | Выполняется после привязки поля к сущности | |

## Что нужно реализовать в наследнике

Класс абстрактный, поэтому наследник обязан реализовать метод [getTypeMask](get-type-mask.md). Он объявлен как `abstract public` и возвращает маску типа из класса `FieldTypeMask`.

Метод [postInitialize](post-initialize.md) сущность вызывает сразу после привязки поля. В классе `Field` он возвращает `null`, наследник переопределяет его, если полю нужна настройка после появления сущности.

## Классы-наследники

| Класс | Что описывает |
| --- | --- |
| [ScalarField](../scalar-field/index.md) | Поле с колонкой в таблице |
| [ExpressionField](../expression-field/index.md) | Вычисляемое выражение в выборке |
| [`Relations\Relation`](../relations/relation/index.md) | Родитель полей-связей между сущностями |
| `UserTypeField` | Поле пользовательского типа |

## Особенности

### Устаревшие методы

В классе остались методы `configureSerialized`, `getDataType`, `getOldDataTypeByClass`, `getOldDataTypeByField`, `getClassByOldDataType`. В докблоке они помечены `@deprecated`, поэтому отдельных страниц у них нет. Свойство `$isSerialized` тоже помечено устаревшим со ссылкой на `ArrayField`.

Для хранения массива строкой в колонке используют поле [ArrayField](../array-field/index.md), а не сериализацию значения через `setSerialized`.

### Массив параметров конструктора

Конструктор принимает вторым аргументом массив `$parameters`. В докблоке массив помечен устаревшим, вместо него используют методы `configure*` и `add*`.

Массив читает ключи `title`, `validation`, `fetch_data_modification`, `save_data_modification`, `serialized` и `connection`. Ключ `serialized` с непустым значением вызывает [setSerialized](set-serialized.md).

Пустое имя поля конструктор отклоняет исключением `Bitrix\Main\SystemException` с текстом `Field name required`.

### Ленивая сборка списков

Валидаторы, модификаторы выборки и модификаторы сохранения собираются при первом вызове метода `get*`. Сначала в список попадает результат callback из массива параметров, затем элементы, добавленные методами `add*`. До первого `get*` метод `add*` только откладывает элемент.

### Возврат объекта поля

Методы [configureTitle](configure-title.md), [setParameter](set-parameter.md), [addValidator](add-validator.md), [addFetchDataModifier](add-fetch-data-modifier.md) и [addSaveDataModifier](add-save-data-modifier.md) возвращают объект поля. Методы [setName](set-name.md), [setEntity](set-entity.md), [resetEntity](reset-entity.md), [setParentField](set-parent-field.md), [setConnection](set-connection.md) и [setSerialized](set-serialized.md) ничего не возвращают.

## Смотрите также

- [ScalarField](../scalar-field/index.md)
- [ExpressionField](../expression-field/index.md)
- [ArrayField](../array-field/index.md)
- [FieldError](../field-error/index.md)
- [Entity](../../entity/index.md)
