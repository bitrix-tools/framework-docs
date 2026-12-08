---
title: Сохранить объект ORM в результат Result::setObject
description: Метод ORM\Data\Result::setObject сохраняет объект ORM записи в результат операции. Объект потом возвращает метод getObject.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Result::setObject` сохраняет объект ORM записи в результат. Методы `DataManager::add` и `update` вызывают его после успешной записи. В своем коде метод нужен, если код сам собирает результат операции ORM и возвращает его вызывающему коду.

Сигнатура метода в классе `Bitrix\Main\ORM\Data\Result`:

```php
public function setObject($object)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| object\* | `Bitrix\Main\ORM\Objectify\EntityObject` | Задает объект ORM записи. Метод не проверяет тип и заменяет ранее сохраненный объект |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Примеры

**Пример.** Код создает объект ORM, сохраняет его в результат и читает обратно. Таблица в базе данных для этого не нужна:

```php
<?php
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Data\Result;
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

$unit = DemoUnitTable::createObject();
$unit->setCode('kg');

$result = new Result();
$result->setObject($unit);

echo $result->getObject()->getCode();
```

Код выведет `kg`.

## Смотрите также

- [Result::getObject](get-object.md)
- [DataManager::createObject](../data-manager/create-object.md)
