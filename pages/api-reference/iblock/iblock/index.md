---
title: Iblock — объект ORM инфоблока
description: 'Класс Bitrix\Iblock\Iblock — объект ORM инфоблока. Объект читает поля инфоблока геттерами и возвращает ORM-класс элементов по ID инфоблока.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Iblock`

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Класс `Iblock` — объект ORM инфоблока. Один объект представляет один инфоблок. Объекты этого класса возвращают `fetchObject()`, `createObject()` и `wakeUpObject()` класса [IblockTable](../iblock-table/index.md).

## Когда использовать

Используйте класс, чтобы работать с одним инфоблоком как с объектом ORM и получить ORM-класс его элементов.

- Получаете ORM-класс элементов по `ID` инфоблока методом `Iblock::wakeUp($iblockId)->getEntityDataClass()`. Если известен символьный код API, достаточно [IblockTable::compileEntity()](../iblock-table/compile-entity.md).
- Читаете поля инфоблока геттерами объекта.
- Передаете объект в `IblockTable::compileEntity()`, чтобы не искать инфоблок повторно.

Объект также принимает `Bitrix\Iblock\Model\Section::compileEntityByIblock($iblock)`: метод возвращает имя ORM-класса разделов `Section{ID}Table`. Как получить разделы, описано в разделе [Получить разделы](../../../modules/iblocks/sections.md#get-sections).

Права пользователя объект не проверяет. Методы `save()` и `delete()` объекта работают через `IblockTable`, поэтому действуют те же ограничения записи, что описаны на странице [IblockTable](../iblock-table/index.md). Для записи инфоблока используйте классический API, например [CIBlock::Update()](../ciblock/update.md).

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [getEntityDataClass](get-entity-data-class.md) | Возвращает полное имя ORM-класса элементов инфоблока | |
| [getEntityDataClassName](get-entity-data-class-name.md) | Возвращает краткое имя ORM-класса элементов инфоблока | |

## Заполнение полей {#fill}

Метод `wakeUp()` не проверяет, что инфоблок существует, и не читает его из базы данных. После него поля объекта пустые. Например, `Iblock::wakeUp($id)->getName()` возвращает `null`, пока не вызван `fill()` или `fillName()`. Если передать `wakeUp()` несуществующий `ID`, ошибки не будет — она проявится позже, например как `null` из `getEntityDataClass()`.

Методы `getEntityDataClass()` и `getEntityDataClassName()` читают поле `API_CODE` сами через `fillApiCode()`. Если передать `API_CODE` в `wakeUp(['ID' => $id, 'API_CODE' => $code])`, дополнительного запроса к базе данных нет.

## Наследование {#inheritance}

Класс наследует `EO_Iblock` — сгенерированный класс объекта ORM для `IblockTable`.

### Унаследованные методы

Методы `wakeUp`, `fill`, `get`, `set`, `save`, `delete` и другие работают как в классе [EntityObject](../../main/orm/objectify/entity-object/index.md).

Именованные методы полей, например `getName()` и `fillApiCode()`, генерируются по полям `IblockTable`. Список полей приведен в разделе [Поля](../iblock-table/index.md#fields).

## Примеры

Примеры показывают получение ORM-класса элементов по `ID` инфоблока и чтение полей объекта.

### Прочитать элементы инфоблока по его ID

Код получает класс элементов инфоблока `1` по его `ID` и выводит названия первых трех элементов.

```php
<?php
use Bitrix\Iblock\Iblock;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$dataClass = Iblock::wakeUp(1)->getEntityDataClass();
if ($dataClass === null)
{
    return;
}

echo 'Класс элементов: ', $dataClass, PHP_EOL;

$rows = $dataClass::getList(['select' => ['ID', 'NAME'], 'order' => ['ID' => 'ASC'], 'limit' => 3])->fetchAll();
foreach ($rows as $element)
{
    echo $element['ID'], ' — ', $element['NAME'], PHP_EOL;
}
```

Например:

```text
Класс элементов: \Bitrix\Iblock\Elements\ElementNewsapicodeTable
1 — Форум производителей одежды в России
2 — Международная выставка одежды Salon De Fashion
3 — Новое веяние в одежде - получено прочное водостойкое соединение
```

### Прочитать поля объекта инфоблока

Код получает объект инфоблока через `fetchObject()` с выборкой нужных полей и читает их геттерами.

```php
<?php
use Bitrix\Iblock\IblockTable;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$iblock = IblockTable::getList([
    'select' => ['ID', 'NAME', 'API_CODE'],
    'filter' => ['=ID' => 1],
])->fetchObject();

if ($iblock === null)
{
    echo 'Инфоблок не найден', PHP_EOL;
    return;
}

echo 'Название: ', $iblock->getName(), PHP_EOL;
echo 'Код API: ', $iblock->getApiCode(), PHP_EOL;
echo 'Имя класса элементов: ', $iblock->getEntityDataClassName(), PHP_EOL;
```

Например:

```text
Название: Новости
Код API: newsapicode
Имя класса элементов: ElementNewsapicodeTable
```

## Смотрите также

- [IblockTable](../iblock-table/index.md)
- [EntityObject — объект записи ORM](../../main/orm/objectify/entity-object/index.md)
- [Получить ORM-класс элементов](../../../modules/iblocks/property-values.md#get-orm-class)
