---
title: Изменить запись Highload-блока DataManager::update
description: Метод update ORM-класса записей изменяет переданные поля записи Highload-блока и заменяет значения множественных полей.
---

{% note info "" %}

**Модуль:** `highloadblock` — подключите методом `Loader::includeModule('highloadblock')`

{% endnote %}

Метод `update` изменяет переданные поля записи, остальные поля сохраняют прежние значения. Вызывайте его у ORM-класса записей. Как получить класс, описано на странице [HighloadBlockTable::compileEntity](../highload-block-table/compile-entity.md).

Сигнатура метода в классе `Bitrix\Highloadblock\DataManager`:

```php
public static function update($primary, array $data)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| primary\* | `int`, `array` | Задает `ID` записи числом или массивом `['ID' => 12]` |
| data\* | `array` | Задает новые значения полей `код поля => значение`. Массив для множественного поля заменяет все прежние значения, пустой массив очищает поле |

## Возвращаемое значение

Метод возвращает объект [Bitrix\Main\ORM\Data\UpdateResult](../../main/orm/data/update-result/index.md). Метод `isSuccess` возвращает `false`, если значения не прошли проверку или обработчик `OnBeforeUpdate` отменил изменение.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Не задан `ID` записи |
| `Bitrix\Main\DB\SqlQueryException` | База данных отклонила запрос |
| `Bitrix\Main\SystemException` | Передано вычисляемое поле `<код поля>_SINGLE` |

## Особенности

- Метод не сообщает, что записи нет. Для несуществующего `ID` он возвращает успешный результат. Если при этом передать множественное поле, метод сохранит его значения, хотя самой записи нет. Проверьте запись до вызова.
- Метод [getAffectedRowsCount](../../main/orm/data/update-result/get-affected-rows-count.md) результата не заменяет такую проверку. В MySQL он возвращает `0` и для отсутствующей записи, и для записи, значения которой не изменились.
- Метод пропускает поля, которых нет в блоке, без ошибки.
- Метод отправляет события `OnBeforeUpdate`, `OnUpdate` и `OnAfterUpdate`.

## Примеры

Для примера нужен блок `Units` со строковыми полями `UF_NAME` и `UF_CODE` и множественным строковым полем `UF_TAGS`.

**Пример.** Код находит единицу измерения по коду и заменяет значения множественного поля:

```php
<?php
use Bitrix\Highloadblock\HighloadBlockTable;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('highloadblock');

$unitsClass = HighloadBlockTable::compileEntity('Units')->getDataClass();

$unit = $unitsClass::getRow([
    'select' => ['ID'],
    'filter' => ['=UF_CODE' => 'kg'],
]);

if ($unit === null)
{
    throw new RuntimeException('Запись не найдена');
}

$result = $unitsClass::update($unit['ID'], [
    'UF_TAGS' => ['mass', 'base'],
]);

if ($result->isSuccess())
{
    echo 'Запись изменена';
}
else
{
    echo implode(PHP_EOL, $result->getErrorMessages());
}
```

## Смотрите также

- [DataManager::add](add.md)
- [Изменить запись](../../../modules/highloadblocks/records.md#update-record)
