---
title: Получить ORM-класс элементов инфоблока Iblock::getEntityDataClass
description: 'Метод Iblock::getEntityDataClass возвращает полное имя ORM-класса элементов инфоблока по его ID или null, если у инфоблока нет символьного кода API.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Метод `Iblock::getEntityDataClass` возвращает полное имя ORM-класса элементов `\Bitrix\Iblock\Elements\Element{ApiCode}Table` для инфоблока. Класс строится из символьного кода API `API_CODE`.

Сигнатура метода в классе `Bitrix\Iblock\Iblock`:

```php
public function getEntityDataClass()
```

## Возвращаемое значение

Метод возвращает строку с именем класса и ведущей обратной косой чертой, например `\Bitrix\Iblock\Elements\ElementNewsapicodeTable`, или `null`.

Метод возвращает `null`, если у инфоблока не заполнен символьный код API или инфоблока с переданным `ID` нет. В обоих случаях PHP выдает предупреждение `E_USER_WARNING` с текстом `API_CODE required for DataClass of iblock #<ID>`. По результату эти случаи не различить. Если отсутствие символьного кода API — обычная ситуация для проекта, сначала проверяйте код методом [getEntityDataClassName()](get-entity-data-class-name.md): он предупреждение не выдает. Проверка самого результата на `null` предупреждение не убирает.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\SystemException` | Объект инфоблока создан через `new Iblock()` и не сохранен: у объекта нет значения `ID`, а чтение `API_CODE` требует первичный ключ |

## Создание класса {#class-loading}

Метод не создает класс. До первого обращения `class_exists($class, false)` возвращает `false`, класс создает автозагрузчик модуля при первом вызове, например `$class::getList()`. Вызывать `IblockTable::compileEntity()` вручную не нужно.

## Примеры

Примеры показывают получение класса элементов по `ID` инфоблока и обработку инфоблока без символьного кода API.

### Прочитать активные элементы инфоблока

Код выбирает инфоблок через `getList()` с нужными полями, проверяет, что объект найден, и читает названия первых двух активных элементов через ORM-класс элементов.

```php
<?php
use Bitrix\Iblock\IblockTable;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$iblock = IblockTable::getList([
    'select' => ['ID', 'API_CODE'],
    'filter' => ['=ID' => 1],
])->fetchObject();

if ($iblock === null)
{
    echo 'Инфоблок не найден', PHP_EOL;
    return;
}

$dataClass = $iblock->getEntityDataClass();
if ($dataClass === null)
{
    echo 'У инфоблока нет символьного кода API', PHP_EOL;
    return;
}

echo 'Класс элементов: ', $dataClass, PHP_EOL;

$rows = $dataClass::query()
    ->where('ACTIVE', 'Y')
    ->setSelect(['ID', 'NAME'])
    ->setOrder(['ID' => 'ASC'])
    ->setLimit(2)
    ->fetchAll();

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
```

### Обработать инфоблок без кода API

Код проверяет имя класса методом `getEntityDataClassName()` и пропускает инфоблок без символьного кода API, поэтому не получает предупреждение PHP.

```php
<?php
use Bitrix\Iblock\Iblock;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$iblock = Iblock::wakeUp(2);

if ($iblock->getEntityDataClassName() === null)
{
    echo 'У инфоблока нет символьного кода API', PHP_EOL;
    return;
}

$dataClass = $iblock->getEntityDataClass();
echo 'Класс элементов: ', $dataClass, PHP_EOL;
```

Например:

```text
У инфоблока нет символьного кода API
```

## Смотрите также

- [Iblock::getEntityDataClassName()](get-entity-data-class-name.md)
- [IblockTable::compileEntity()](../iblock-table/compile-entity.md)
- [Получить ORM-класс элементов](../../../modules/iblocks/property-values.md#get-orm-class)
