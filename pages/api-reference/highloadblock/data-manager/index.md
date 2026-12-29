---
title: '{Имя блока}Table — ORM-класс записей Highload-блока'
description: Класс Bitrix\Highloadblock\DataManager — базовый для ORM-классов записей Highload-блоков. Методы изменения записей, события и ограничения массовых методов.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Highloadblock` у базового класса `DataManager`, глобальное у класса записей

**Модуль:** `highloadblock` — подключите методом `Loader::includeModule('highloadblock')`

{% endnote %}

## Когда использовать

Для каждого Highload-блока модуль создает ORM-класс записей. Имя класса складывается из имени блока и слова `Table`, для блока `Units` это `\UnitsTable`. Через него читают, добавляют, изменяют и удаляют записи.

Перед обращением к классу вызовите [HighloadBlockTable::compileEntity](../highload-block-table/compile-entity.md), без этого вызова класс недоступен. Все классы записей наследуют абстрактный класс `Bitrix\Highloadblock\DataManager`, его методы описаны ниже.

{% note warning "" %}

Методы класса не проверяют права пользователя. Проверьте их до вызова методом [getOperationsName](../highload-block-rights-table/get-operations-name.md).

{% endnote %}

Сценарии с записями собраны в статье [Работа с записями](../../../modules/highloadblocks/records.md).

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [add](add.md) | Добавляет запись и значения множественных полей | |
| [update](update.md) | Изменяет запись | |
| [delete](delete.md) | Удаляет запись, значения ее множественных полей и файлы | |
| [getHighloadBlock](get-highload-block.md) | Возвращает описание блока, для которого создан класс | |

## События записей {#events}

Методы `add`, `update` и `delete` отправляют события ORM-класса. Обработчик регистрируют методом [EventManager::addEventHandler](../../main/orm/event-manager/add-event-handler.md) из пространства имен `Bitrix\Main\ORM`.

| Событие | Когда вызывается | Можно отменить операцию |
| --- | --- | --- |
| `OnBeforeAdd` | При добавлении, до проверки полей | Да |
| `OnAdd` | При добавлении, после проверки полей и до записи | Нет |
| `OnAfterAdd` | При добавлении, после записи | Нет |
| `OnBeforeUpdate` | При изменении, до проверки полей | Да |
| `OnUpdate` | При изменении, после проверки полей и до записи | Нет |
| `OnAfterUpdate` | При изменении, после записи | Нет |
| `OnBeforeDelete` | При удалении, до запроса к базе данных | Да |
| `OnDelete` | При удалении, после обработчиков `OnBeforeDelete` и до запроса к базе данных | Нет |
| `OnAfterDelete` | При удалении, после очистки связанных данных | Нет |

Параметры событий и примеры обработчиков приведены в статье [События записей и права доступа](../../../modules/highloadblocks/events.md).

## Наследование {#inheritance}

Класс наследует [Bitrix\Main\ORM\Data\DataManager](../../main/orm/data/data-manager/index.md). Методы выборки `getList`, `getById`, `getByPrimary`, `getRow`, `getCount` и `query` работают как в базовом классе.

{% note warning "" %}

Не записывайте множественные поля методами [addMulti](../../main/orm/data/data-manager/add-multi.md) и [updateMulti](../../main/orm/data/data-manager/update-multi.md). Они сохраняют массив в записи, но не обновляют отдельные значения, по которым работает фильтр `<код поля>_SINGLE`. Вызывайте `add` и `update` для каждой записи.

{% endnote %}

## Примеры

Для примера нужен блок `Units` со строковыми полями `UF_NAME` и `UF_CODE` и множественным строковым полем `UF_TAGS`.

**Пример.** Код получает класс записей и выбирает единицы измерения, у которых среди значений `UF_TAGS` есть `mass`:

```php
<?php
use Bitrix\Highloadblock\HighloadBlockTable;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('highloadblock');

$unitsClass = HighloadBlockTable::compileEntity('Units')->getDataClass();

$units = $unitsClass::getList([
    'select' => ['ID', 'UF_NAME', 'UF_CODE'],
    'filter' => ['=UF_TAGS_SINGLE' => 'mass'],
    'order' => ['ID' => 'ASC'],
])->fetchAll();

foreach ($units as $unit)
{
    echo $unit['UF_NAME'] . ' — ' . $unit['UF_CODE'] . PHP_EOL;
}
```

## Смотрите также

- [HighloadBlockTable::compileEntity](../highload-block-table/compile-entity.md)
- [Производительность Highload-блоков](../../../modules/highloadblocks/performance.md)
