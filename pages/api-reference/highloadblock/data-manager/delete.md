---
title: Удалить запись Highload-блока DataManager::delete
description: Метод delete ORM-класса записей удаляет запись Highload-блока вместе со значениями множественных полей и файлами.
---

{% note info "" %}

**Модуль:** `highloadblock` — подключите методом `Loader::includeModule('highloadblock')`

{% endnote %}

Метод `delete` удаляет запись, значения ее множественных полей и файлы из файловых полей. Вызывайте его у ORM-класса записей. Как получить класс, описано на странице [HighloadBlockTable::compileEntity](../highload-block-table/compile-entity.md).

Сигнатура метода в классе `Bitrix\Highloadblock\DataManager`:

```php
public static function delete($primary)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| primary\* | `int`, `array` | Задает `ID` записи числом или массивом `['ID' => 12]` |

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\ORM\Data\DeleteResult`. Метод `isSuccess` возвращает `false`, если обработчик `OnBeforeDelete` отменил удаление.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Не задан `ID` записи |
| `Bitrix\Main\DB\SqlQueryException` | База данных отклонила запрос |

## Особенности

- Метод не сообщает, что записи нет. Для несуществующего `ID` он возвращает успешный результат и вызывает предупреждение PHP. Проверьте запись до вызова.
- Метод не проверяет, ссылаются ли на запись другие блоки и свойства инфоблоков. Как обработать такие ссылки, описано в статье [Связи и справочники на Highload-блоках](../../../modules/highloadblocks/relations-and-directories.md).
- Метод отправляет события `OnBeforeDelete`, `OnDelete` и `OnAfterDelete`.

## Примеры

Для примера нужен блок `Units` со строковым полем `UF_CODE`.

**Пример.** Код находит единицу измерения по коду и удаляет ее:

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

$result = $unitsClass::delete($unit['ID']);

if ($result->isSuccess())
{
    echo 'Запись удалена';
}
else
{
    echo implode(PHP_EOL, $result->getErrorMessages());
}
```

## Смотрите также

- [DataManager::update](update.md)
- [HighloadBlockTable::delete](../highload-block-table/delete.md)
