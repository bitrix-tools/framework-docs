---
title: Задать свою функцию кодирования ArrayField::configureSerializeCallback
description: Метод ArrayField::configureSerializeCallback задает функцию, которая кодирует массив в строку перед записью в базу данных.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ArrayField::configureSerializeCallback` задает функцию, которая кодирует массив в строку перед записью в базу данных. Тип формата поля становится `custom`.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\ArrayField`:

```php
public function configureSerializeCallback($callback)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| callback\* | `callable` | Задает функцию кодирования. Функция получает значение поля и возвращает строку для колонки |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает объект поля, поэтому вызов можно продолжить цепочкой.

## Особенности

- Метод заменяет только функцию кодирования. Функция декодирования остается прежней, по умолчанию — [decodeJson](decode-json.md). Задайте парную функцию методом [configureUnserializeCallback](configure-unserialize-callback.md), иначе выборка не сможет декодировать строку своего формата.
- Метод не проверяет, что `callback` можно вызвать. Ошибка появится при первой записи значения.
- Вызов [configureSerializationJson](configure-serialization-json.md) или [configureSerializationPhp](configure-serialization-php.md) после метода заменяет функцию кодирования.

## Примеры

**Пример.** Поле `CODES` хранит массив строкой через запятую. Код задает обе функции, создает таблицу, добавляет запись и выбирает ее. Блок `finally` удаляет таблицу:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\ArrayField;
use Bitrix\Main\ORM\Fields\IntegerField;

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
            (new ArrayField('CODES'))
                ->configureSerializeCallback(function ($value)
                {
                    return implode(',', $value);
                })
                ->configureUnserializeCallback(function ($value)
                {
                    return explode(',', $value);
                }),
        ];
    }
}

DemoUnitTable::getEntity()->createDbTable();

try
{
    $field = DemoUnitTable::getEntity()->getField('CODES');
    echo $field->getSerializationType() . ' ' . $field->encode(['kg', 'g']) . "\n";

    $id = DemoUnitTable::add(['CODES' => ['kg', 'g']])->getId();
    $row = DemoUnitTable::getById($id)->fetch();

    echo implode(' ', $row['CODES']);
}
finally
{
    Application::getConnection()->dropTable(DemoUnitTable::getTableName());
}
```

Код выведет:

```text
custom kg,g
kg g
```

## Смотрите также

- [ArrayField::configureUnserializeCallback](configure-unserialize-callback.md)
- [ArrayField::encode](encode.md)
- [ArrayField::getSerializationType](get-serialization-type.md)
