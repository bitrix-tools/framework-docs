---
title: Получить значение поля EntityObject::get
description: Метод EntityObject::get возвращает значение поля объекта ORM по имени — несохраненное или прочитанное из базы данных, а также значение runtime-поля запроса.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityObject::get` возвращает значение поля объекта по имени. Это универсальная форма именованных методов `getName`, `getCode` и других. Имя поля можно передать из переменной.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\EntityObject`:

```php
final public function get($fieldName)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| fieldName\* | `string` | Задает имя поля ORM-класса или runtime-поля запроса. Регистр не важен |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает несохраненное значение поля, если оно есть, иначе значение, прочитанное из базы данных. Если значения нет, метод возвращает `null`.

Значение ссылки `Reference` — объект связанной записи. Значение связи `OneToMany` или [`ManyToMany`](../../fields/relations/many-to-many/index.md) — коллекция [Collection](../collection/index.md).

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Поля нет ни в ORM-классе, ни среди runtime-полей объекта |

## Особенности

- Метод возвращает значения runtime-полей, которые запрос добавил в объект, например через `registerRuntimeField`. Для них обращение `$object['FIELD']` выбрасывает `Bitrix\Main\ArgumentException`.
- Если свой класс объекта объявляет именованный метод поля, например `getName`, метод `get('NAME')` вызывает его и передает ему остальные аргументы.
- Чтобы получить исключение вместо `null` для поля без значения, используйте [require](require.md).

## Примеры

**Пример.** Код выбирает язык `en` с runtime-полем `NAME_LENGTH` и читает поля по имени:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;
use Bitrix\Main\ORM\Fields\ExpressionField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$language =
    LanguageTable::query()
        ->registerRuntimeField(new ExpressionField('NAME_LENGTH', 'LENGTH(%s)', 'NAME'))
        ->setSelect(['LID', 'NAME', 'NAME_LENGTH'])
        ->where('LID', 'en')
        ->fetchObject()
;

foreach (['name', 'NAME_LENGTH'] as $fieldName)
{
    echo $fieldName . ' ' . $language->get($fieldName) . "\n";
}
```

Код выведет:

```text
name English
NAME_LENGTH 7
```

## Смотрите также

- [EntityObject::set](set.md)
- [EntityObject::require](require.md)
- [EntityObject::remindActual](remind-actual.md)
- [EntityObject::offsetGet](offset-get.md)
