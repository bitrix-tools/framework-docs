---
title: HighloadBlockTable — ORM-класс Highload-блоков
description: Класс Bitrix\Highloadblock\HighloadBlockTable создает, изменяет и удаляет Highload-блоки и возвращает ORM-класс для работы с записями блока.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Highloadblock`

**Модуль:** `highloadblock` — подключите методом `Loader::includeModule('highloadblock')`

{% endnote %}

## Когда использовать

Класс `HighloadBlockTable` управляет самими блоками, а не записями в них:

- методы [add](add.md), [update](update.md) и [delete](delete.md) создают, изменяют и удаляют блок вместе с таблицей записей,
- метод [compileEntity](compile-entity.md) возвращает ORM-описание, из которого получают класс записей,
- методы выборки `getList`, `getById`, `query` читают список блоков.

С записями блока работает другой класс — наследник [DataManager](../data-manager/index.md). Его имя возвращает метод `getDataClass` ORM-описания.

Пошаговое создание блока с полями описано в статье [Создание, настройка и перенос Highload-блоков](../../../modules/highloadblocks/manage-highloadblocks.md).

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [add](add.md) | Создает блок и таблицу для его записей | |
| [update](update.md) | Изменяет имя блока и имя таблицы с записями | |
| [delete](delete.md) | Удаляет блок, его поля, записи, файлы, названия и права доступа | |
| [resolveHighloadblock](resolve-highloadblock.md) | Возвращает описание блока по `ID` или имени | |
| [compileEntity](compile-entity.md) | Возвращает ORM-описание записей блока | |
| [compileEntityId](compile-entity-id.md) | Возвращает идентификатор блока для пользовательских полей | |

## Поля {#fields}

| Поле | Тип | Описание |
| --- | --- | --- |
| `ID` | `IntegerField` | Идентификатор блока. Первичный ключ, значение назначается автоматически |
| `NAME` | `StringField` | Имя блока, из которого складывается имя ORM-класса записей. Обязательное поле |
| `TABLE_NAME` | `StringField` | Имя таблицы с записями блока. Обязательное поле |
| `FIELDS_COUNT` | `ExpressionField` | Количество пользовательских полей блока. Вычисляется при выборке |
| `LANG` | `Reference` | Связь с [HighloadBlockLangTable](../highload-block-lang-table/index.md), название блока на языке текущего запроса |

### Требования к имени блока и таблицы {#name-rules}

| Поле | Допустимые символы | Длина | Дополнительные условия |
| --- | --- | --- | --- |
| `NAME` | Латинские буквы и цифры, первая буква заглавная | До 100 символов | Уникально среди блоков, не заканчивается на `Table` в любом регистре, не равно `Collection` в любом регистре |
| `TABLE_NAME` | Строчные латинские буквы, цифры и знак подчеркивания | До 64 символов | Уникально среди блоков, таблицы с таким именем нет в базе данных |

## Наследование {#inheritance}

Класс наследует [Bitrix\Main\ORM\Data\DataManager](../../main/orm/data/data-manager/index.md). Методы выборки `getList`, `getById`, `getByPrimary`, `getRow`, `getCount` и `query` работают как в базовом классе. Метод `fetchObject` возвращает объект [HighloadBlock](../highload-block/index.md).

| Метод | Особенность реализации |
| --- | --- |
| [cleanCache](../../main/orm/data/data-manager/clean-cache.md) | Дополнительно очищает кеш свойства инфоблока Справочник |

## Примеры

**Пример.** Код выводит имя, количество полей и название каждого блока на языке текущего запроса:

```php
<?php
use Bitrix\Highloadblock\HighloadBlockTable;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('highloadblock');

$blocks = HighloadBlockTable::getList([
    'select' => ['ID', 'NAME', 'FIELDS_COUNT', 'LANG_NAME' => 'LANG.NAME'],
    'order' => ['NAME' => 'ASC'],
])->fetchAll();

foreach ($blocks as $block)
{
    echo $block['NAME'] . ', полей ' . $block['FIELDS_COUNT'] . ', название ' . ($block['LANG_NAME'] ?? 'не задано') . PHP_EOL;
}
```

## Смотрите также

- [Архитектура Highload-блоков](../../../modules/highloadblocks/architecture.md)
- [HighloadBlock](../highload-block/index.md)
- [DataManager](../data-manager/index.md)
