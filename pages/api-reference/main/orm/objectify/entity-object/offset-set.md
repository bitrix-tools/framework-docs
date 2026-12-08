---
title: Записать поле как элемент массива EntityObject::offsetSet
description: Метод EntityObject::offsetSet реализует ArrayAccess. Присваивание $object['FIELD'] = $value задает значение поля объекта ORM, как метод set.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityObject::offsetSet` реализует метод интерфейса `ArrayAccess`. PHP вызывает его для присваивания `$object['NAME'] = $value`. Метод задает значение поля через [set](set.md).

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\EntityObject`:

```php
public function offsetSet($offset, $value): void
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| offset\* | `string` | Задает имя поля ORM-класса. Регистр не важен |
| value\* | `mixed` | Задает значение поля |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод ничего не возвращает.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Имя поля не задано, например при записи `$object[] = $value`. Текст исключения — `Field name should be set` |
| `Bitrix\Main\ArgumentException` | Поля нет в ORM-классе |
| `Bitrix\Main\SystemException` | Поле нельзя изменить, например оно входит в первичный ключ сохраненного объекта. Полный список случаев — на странице [set](set.md) |

## Примеры

**Пример.** Код задает поля объекта через синтаксис массива. Запроса к базе данных нет, поэтому таблица не нужна:

```php
<?php
use Bitrix\Main\ArgumentException;
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUnitTable extends DataManager
{
    public static function getTableName()
    {
        return 'demo_api_measure_units';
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

$unit = DemoUnitTable::createObject();
$unit['CODE'] = 'kg';
$unit['name'] = 'Kilogram';

echo json_encode($unit->collectValues()) . "\n";

try
{
    $unit[] = 'g';
}
catch (ArgumentException $exception)
{
    echo $exception->getMessage();
}
```

Код выведет:

```text
{"CODE":"kg","NAME":"Kilogram"}
Field name should be set
```

## Смотрите также

- [EntityObject::set](set.md)
- [EntityObject::offsetGet](offset-get.md)
- [EntityObject::offsetUnset](offset-unset.md)
