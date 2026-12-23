---
title: ScalarField — базовый класс скалярных полей ORM
description: Абстрактный класс Bitrix\Main\ORM\Fields\ScalarField задает общие настройки полей с колонкой в таблице — первичный ключ, автоинкремент, обязательность, NULL, уникальность, значение по умолчанию и имя колонки.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\ORM\Fields`

**Модуль:** `main` — подключать отдельно не нужно

**Доступно с версии:** 17.5.12

{% endnote %}

## Когда использовать

Класс `ScalarField` — абстрактный родитель полей, у которых есть своя колонка в таблице, например `IntegerField`, `StringField`, `DatetimeField`. Объект `ScalarField` напрямую не создают. Методы класса вызывают у объекта конкретного поля, когда описывают поля в методе `getMap` ORM-класса.

Методы `configure*` задают свойства поля — первичный ключ, автоинкремент, обязательность, `NULL`, уникальность, значение по умолчанию, имя колонки. Каждый метод `configure*` возвращает объект поля, поэтому настройки записывают цепочкой. Методы `is*` и `get*` читают эти свойства.

Старое имя класса `Bitrix\Main\Entity\ScalarField` работает как псевдоним.

**Пример.** Метод `getMap` описывает три поля. Поле `ID` — первичный ключ, значение которого создает база данных. Поле `CODE` обязательно при добавлении записи. Поле `NAME` допускает `NULL`. Затем код проверяет настройки поля `ID`:

```php
<?php
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUnitTable extends DataManager
{
    public static function getTableName()
    {
        return 'demo_api_units';
    }

    public static function getMap()
    {
        return [
            (new IntegerField('ID'))->configurePrimary()->configureAutocomplete(),
            (new StringField('CODE'))->configureRequired(),
            (new StringField('NAME'))->configureNullable(),
        ];
    }
}

$field = DemoUnitTable::getEntity()->getField('ID');

var_dump($field->isPrimary(), $field->isAutocomplete());
```

Код выведет:

```text
bool(true)
bool(true)
```

## Методы класса

### Настройка поля

| Метод | Описание | С версии |
| --- | --- | --- |
| [configurePrimary](configure-primary.md) | Включает поле в первичный ключ | |
| [configureAutocomplete](configure-autocomplete.md) | Отмечает поле автоинкрементом, значение которого создает база данных | |
| [configureRequired](configure-required.md) | Делает поле обязательным при добавлении и изменении записи | |
| [configureNullable](configure-nullable.md) | Разрешает полю значение `NULL` | |
| [configureUnique](configure-unique.md) | Отмечает поле уникальным, чтобы `createDbTable` создал уникальный индекс | |
| [configureDefaultValue](configure-default-value.md) | Задает значение по умолчанию или функцию, которая его вычисляет | |
| [configureColumnName](configure-column-name.md) | Задает имя колонки в таблице, если оно отличается от имени поля | |
| [configurePrivate](configure-private.md) | Запрещает поле в фильтре, а в выборке — пока запрос не разрешит приватные поля | |
| [configureBinary](configure-binary.md) | Отмечает поле с двоичными данными | |
| [configureFulltext](configure-fulltext.md) | Отмечает поле для полнотекстового поиска | |

### Чтение настроек

| Метод | Описание | С версии |
| --- | --- | --- |
| [isPrimary](is-primary.md) | Проверяет, входит ли поле в первичный ключ | |
| [isAutocomplete](is-autocomplete.md) | Проверяет, отмечено ли поле автоинкрементом | |
| [isRequired](is-required.md) | Проверяет, обязательно ли поле | |
| [isNullable](is-nullable.md) | Проверяет, допускает ли поле `NULL` | |
| [isUnique](is-unique.md) | Проверяет, отмечено ли поле уникальным | |
| [getDefaultValue](get-default-value.md) | Возвращает значение по умолчанию | |
| [getColumnName](get-column-name.md) | Возвращает имя колонки в таблице | |
| [isPrivate](is-private.md) | Проверяет, отмечено ли поле приватным | |
| [isBinary](is-binary.md) | Проверяет, отмечено ли поле как поле с двоичными данными | |
| [isFulltext](is-fulltext.md) | Проверяет, отмечено ли поле для полнотекстового поиска | |

### Другие методы

| Метод | Описание | С версии |
| --- | --- | --- |
| [setColumnName](set-column-name.md) | Задает имя колонки без возврата объекта поля | |
| [isValueEmpty](is-value-empty.md) | Проверяет, считается ли значение пустым для обязательного поля | |
| [getGetterTypeHint](get-getter-type-hint.md) | Возвращает тип значения геттера объекта ORM | |
| [getSetterTypeHint](get-setter-type-hint.md) | Возвращает тип значения, который принимает сеттер объекта ORM | |

## Что меняется в таблице при createDbTable

Метод [Entity::createDbTable](../../entity/create-db-table.md) создает таблицу по описанию полей. Для MySQL метод переводит настройки `ScalarField` в SQL по таблице ниже. Если в настройках соединения задан параметр `engine`, метод добавляет `Engine=…` в конец `CREATE TABLE`.

| Настройка | Что попадает в SQL |
| --- | --- |
| [configurePrimary](configure-primary.md) | Колонка поля в `PRIMARY KEY` |
| [configureAutocomplete](configure-autocomplete.md) | `AUTO_INCREMENT` у колонки |
| [configureNullable](configure-nullable.md) | Колонка без `NOT NULL`. Без этой настройки каждая колонка получает `NOT NULL` |
| [configureUnique](configure-unique.md) | Уникальный индекс `CREATE UNIQUE INDEX` с именем поля |
| [configureColumnName](configure-column-name.md) | Заданное имя колонки вместо имени поля |

Настройки `configureRequired`, `configureDefaultValue`, `configurePrivate`, `configureBinary` и `configureFulltext` в SQL таблицы не попадают. Например, значение по умолчанию не становится `DEFAULT` колонки. Тип колонки зависит от класса поля, а не от `ScalarField`. Готовые запросы без выполнения возвращает метод [Entity::compileDbTableStructureDump](../../entity/compile-db-table-structure-dump.md).

## Наследование

Класс наследует [Field](../field/index.md) и реализует интерфейсы `IStorable` и [ITypeHintable](../i-type-hintable/index.md).

### Классы полей

Класс `ScalarField` абстрактный. В `getMap` используют наследников класса.

| Класс | Родитель | Собственные методы настройки |
| --- | --- | --- |
| `IntegerField` | `ScalarField` | `configureSize` |
| `FloatField` | `ScalarField` | `configurePrecision`, `configureScale` |
| `DecimalField` | `FloatField` | Нет |
| `StringField` | `ScalarField` | `configureSize`, `configureFormat` |
| `TextField` | `StringField` | `configureLong` |
| `BooleanField` | `ScalarField` | `configureValues`, `configureStorageValues` |
| `DateField` | `ScalarField` | `configureFormat` |
| [DatetimeField](../datetime-field/index.md) | `DateField` | `configureUseTimezone`, `configureDefaultValueNow` |
| [EnumField](../enum-field/index.md) | `ScalarField` | `configureValues` |
| [ArrayField](../array-field/index.md) | `ScalarField` | `configureSerializationJson`, `configureSerializationPhp`, `configureSerializeCallback`, `configureUnserializeCallback` |
| `JsonField` | `ScalarField` | Нет |
| [`ObjectField`](../object-field/index.md) | `ScalarField` | `configureObjectClass`, `configureSerializeCallback`, `configureUnserializeCallback` |
| [`CryptoField`](../crypto-field/index.md) | `TextField` | Нет |
| [`SecretField`](../secret-field/index.md) | `CryptoField` | `configureSecretLength` |

### Реализация методов базового класса

| Метод | Особенность реализации |
| --- | --- |
| `__construct($name, $parameters = [])` | Читает из массива `parameters` ключи `primary`, `unique`, `required`, `autocomplete`, `private`, `nullable`, `binary`, `fulltext`, `column_name` и `default_value`. Без `column_name` имя колонки совпадает с именем поля. Массив `parameters` — старый формат настроек, для нового кода используйте методы `configure*` |
| `getTypeMask` | Возвращает `FieldTypeMask::SCALAR` — признак поля с колонкой в таблице |

### Унаследованные методы

| Класс | Методы |
| --- | --- |
| `Bitrix\Main\ORM\Fields\Field` | `getName`, `setName`, `getTitle`, `configureTitle`, `getEntity`, `setEntity`, `getConnection` — работают как в классе `Field` |
| `Bitrix\Main\ORM\Fields\Field` | `addValidator`, `getValidators`, `validateValue`, `addFetchDataModifier`, `getFetchDataModifiers`, `addSaveDataModifier`, `getSaveDataModifiers`, `modifyValueBeforeSave` — задают проверку и преобразование значений |

## Смотрите также

- [Концепции ORM: первичный ключ, обязательные поля и NULL](../../../../../orm/orm-concepts.md)
- [Entity::createDbTable](../../entity/create-db-table.md)
- [DataManager::checkFields](../../data/data-manager/check-fields.md)
- [DatetimeField](../datetime-field/index.md)
