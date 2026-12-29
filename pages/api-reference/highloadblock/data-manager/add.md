---
title: Добавить запись Highload-блока DataManager::add
description: Метод add ORM-класса записей добавляет запись в Highload-блок, проверяет пользовательские поля и сохраняет множественные значения.
---

{% note info "" %}

**Модуль:** `highloadblock` — подключите методом `Loader::includeModule('highloadblock')`

{% endnote %}

Метод `add` проверяет пользовательские поля и добавляет запись в Highload-блок. Вызывайте его у ORM-класса записей. Как получить класс, описано на странице [HighloadBlockTable::compileEntity](../highload-block-table/compile-entity.md).

Сигнатура метода в классе `Bitrix\Highloadblock\DataManager`:

```php
public static function add(array $data)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| data\* | `array` | Задает значения полей `код поля => значение`. Для множественного поля передайте массив значений |

Форматы значений для файлов, привязок и других типов описаны в статье [Работа с записями](../../../modules/highloadblocks/records.md).

## Возвращаемое значение

Метод возвращает объект [Bitrix\Main\ORM\Data\AddResult](../../main/orm/data/add-result/index.md):

- при успехе метод [getId](../../main/orm/data/add-result/get-id.md) возвращает `ID` записи,
- при ошибке проверки метод `getErrorMessages` возвращает тексты ошибок, например о пустом обязательном поле.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\DB\SqlQueryException` | База данных отклонила запрос |
| `Bitrix\Main\SystemException` | Передано вычисляемое поле `<код поля>_SINGLE` |

## Особенности

- Метод пропускает поля, которых нет в блоке, без ошибки. Проверяйте коды полей до вызова.
- Метод может не сообщить, что не передано обязательное поле. Например, без ключа множественного, целочисленного или файлового поля он добавит запись и вернет успешный результат. Передавайте все обязательные поля, тогда пустое значение попадет в ошибки.
- Не передавайте ключ `ID`. Запись получит переданный номер, но `getId` вернет другой, и к нему же метод привяжет значения множественных полей.
- Из множественного поля метод убирает пустые строки, `null` и `false`.
- Метод отправляет события `OnBeforeAdd`, `OnAdd` и `OnAfterAdd`. Обработчик `OnBeforeAdd` может отменить добавление.

## Примеры

Для примера нужен блок `Units` со строковыми полями `UF_NAME` и `UF_CODE` и множественным строковым полем `UF_TAGS`.

**Пример.** Код добавляет единицу измерения и выводит `ID` записи или ошибки:

```php
<?php
use Bitrix\Highloadblock\HighloadBlockTable;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('highloadblock');

$unitsClass = HighloadBlockTable::compileEntity('Units')->getDataClass();

$result = $unitsClass::add([
    'UF_NAME' => 'Килограмм',
    'UF_CODE' => 'kg',
    'UF_TAGS' => ['mass', 'si'],
]);

if ($result->isSuccess())
{
    echo 'Добавлена запись ' . $result->getId();
}
else
{
    echo implode(PHP_EOL, $result->getErrorMessages());
}
```

## Смотрите также

- [DataManager::update](update.md)
- [События записей](index.md#events)
