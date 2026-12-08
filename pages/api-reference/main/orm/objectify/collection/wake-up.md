---
title: Создать коллекцию по готовым данным Collection::wakeUp
description: Статический метод Collection::wakeUp создает коллекцию объектов существующих записей по первичным ключам или готовым значениям полей без запроса к базе данных.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Collection::wakeUp` создает коллекцию объектов для записей, которые уже есть в базе данных. Метод не обращается к базе данных, поэтому объекты получают только переданные значения. Метод [fill](fill.md) загружает недостающие поля.

Обычно вызывают [DataManager::wakeUpCollection](../../data/data-manager/wake-up-collection.md) таблицы. Он находит класс коллекции и вызывает этот метод. Сам `wakeUp` вызывают у класса коллекции таблицы, например `EO_Language_Collection` или своего класса из [getCollectionClass](../../data/data-manager/get-collection-class.md). У базового класса `Collection` метод не работает, потому что у него не задано свойство `$dataClass`.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\Collection`:

```php
final public static function wakeUp($rows)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| rows\* | `array` | Задает записи. Элемент — значение первичного ключа или массив значений полей с первичным ключом. Формат элемента такой же, как у [EntityObject::wakeUp](../entity-object/wake-up.md) |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает коллекцию класса, у которого его вызвали. Объекты коллекции находятся в состоянии существующей записи. Отметок [add](add.md) у них нет, поэтому [filter](filter.md) работает сразу.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | В массиве значений нет поля первичного ключа или его значение `null` |
| `Bitrix\Main\ArgumentException` | В метод передали одно значение, а первичный ключ таблицы составной |
| `Bitrix\Main\ArgumentException` | У таблицы нет поля из массива значений |

## Примеры

**Пример.** Код создает коллекцию языков из массивов значений. Для `ru` код передает только ключ:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$collectionClass = LanguageTable::getCollectionClass();
$languages = $collectionClass::wakeUp([
    ['LID' => 'en', 'NAME' => 'English'],
    'ru',
]);

echo json_encode($languages->getNameList());
```

Код выведет `["English",null]`. Код не передал и не загрузил название `ru`.

## Смотрите также

- [DataManager::wakeUpCollection](../../data/data-manager/wake-up-collection.md)
- [EntityObject::wakeUp](../entity-object/wake-up.md)
- [Collection::fill](fill.md)
