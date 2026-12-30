---
title: Узнать имя ORM-класса элементов инфоблока Iblock::getEntityDataClassName
description: 'Метод Iblock::getEntityDataClassName возвращает краткое имя класса элементов Element{ApiCode}Table без пространства имен или null, если у инфоблока нет символьного кода API.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Метод `Iblock::getEntityDataClassName` возвращает краткое имя ORM-класса элементов инфоблока без пространства имен. Метод нужен, чтобы узнать имя класса строкой без обращения к самому классу. Для запросов к элементам используйте [getEntityDataClass()](get-entity-data-class.md).

Сигнатура метода в классе `Bitrix\Iblock\Iblock`:

```php
public function getEntityDataClassName()
```

## Возвращаемое значение

Метод возвращает строку из префикса `Element`, символьного кода API с прописной первой буквой и суффикса `Table`. Код `news` дает имя `ElementNewsTable`. Полное имя класса с пространством имен возвращает [getEntityDataClass()](get-entity-data-class.md).

Метод возвращает `null`, если у инфоблока не заполнен символьный код API или инфоблока с переданным `ID` нет. Предупреждение PHP при этом не выдается. По результату эти случаи не различить.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\SystemException` | Объект инфоблока создан через `new Iblock()` и не сохранен: у объекта нет значения `ID`, а чтение `API_CODE` требует первичный ключ |

## Примеры

Примеры показывают краткое имя класса по `ID` инфоблока и имя, построенное по переданному коду API.

### Узнать имя класса по ID инфоблока

Код получает объект инфоблока `1` методом `wakeUp()` и выводит краткое и полное имена класса его элементов.

```php
<?php
use Bitrix\Iblock\Iblock;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$iblock = Iblock::wakeUp(1);

echo 'Имя класса: ', $iblock->getEntityDataClassName(), PHP_EOL;
echo 'Полное имя: ', $iblock->getEntityDataClass(), PHP_EOL;
```

Например:

```text
Имя класса: ElementNewsapicodeTable
Полное имя: \Bitrix\Iblock\Elements\ElementNewsapicodeTable
```

### Построить имя класса по коду API

Код передает код API в `wakeUp()`, поэтому метод строит имя без запроса к базе данных. Метод не сверяет переданный код с базой данных. Первая буква кода в имени становится прописной.

```php
<?php
use Bitrix\Iblock\Iblock;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$iblock = Iblock::wakeUp(['ID' => 1, 'API_CODE' => 'news']);

echo 'Имя класса: ', $iblock->getEntityDataClassName(), PHP_EOL;
```

Код выведет:

```text
Имя класса: ElementNewsTable
```

## Смотрите также

- [Iblock::getEntityDataClass()](get-entity-data-class.md)
- [Iblock](index.md)
