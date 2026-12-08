---
title: Сделать поле обязательным ScalarField::configureRequired
description: Метод ScalarField::configureRequired делает поле обязательным. ORM не добавит запись без значения поля и не сохранит пустое значение при изменении.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ScalarField::configureRequired` делает поле обязательным. Поле проверяет метод [DataManager::checkFields](../../data/data-manager/check-fields.md), который вызывают методы `add` и `update`. Для пустого обязательного поля результат получает ошибку [FieldError](../field-error/index.md) с кодом `BX_EMPTY_REQUIRED`.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\ScalarField`:

```php
public function configureRequired($value = true)
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| value | `bool` | Делает поле обязательным при `true` и необязательным при `false`. Метод приводит значение к `bool`. По умолчанию — `true` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает объект поля, поэтому вызов можно продолжить цепочкой.

## Особенности

- При `add` ошибка возникает, если поля нет в данных или значение пустое.
- При `update` ошибка возникает, только если поле передано с пустым значением. Если поле не передано, `update` проходит проверку.
- Пустое значение определяет метод [isValueEmpty](is-value-empty.md). Пустыми считаются `null`, `''` и `false`, а `0` и `'0'` — нет. Наследники `BooleanField`, `TextField`, `ArrayField`, `JsonField` проверяют пустоту по-своему.
- Если у поля есть [значение по умолчанию](configure-default-value.md), `add` подставляет его до проверки, и ошибки не будет.
- Настройка не попадает в SQL таблицы. `NOT NULL` в колонке зависит от [configureNullable](configure-nullable.md).

## Примеры

**Пример.** Код создает временную таблицу и пробует добавить запись без обязательного поля `CODE`. Затем код изменяет запись без поля `CODE`. Блок `finally` удаляет таблицу:

```php
<?php
use Bitrix\Main\Application;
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
            new StringField('NAME'),
        ];
    }
}

DemoUnitTable::getEntity()->createDbTable();

try
{
    $result = DemoUnitTable::add(['NAME' => 'Kilogram']);
    echo $result->getErrors()[0]->getCode() . "\n";

    $id = DemoUnitTable::add(['CODE' => 'kg', 'NAME' => 'Kilogram'])->getId();
    $result = DemoUnitTable::update($id, ['NAME' => 'Kilogramme']);
    var_dump($result->isSuccess());
}
finally
{
    Application::getConnection()->dropTable(DemoUnitTable::getTableName());
}
```

Код выведет:

```text
BX_EMPTY_REQUIRED
bool(true)
```

## Смотрите также

- [ScalarField::isRequired](is-required.md)
- [ScalarField::isValueEmpty](is-value-empty.md)
- [DataManager::checkFields](../../data/data-manager/check-fields.md)
