---
title: ElementTable — ORM-класс элементов инфоблоков
description: Класс Bitrix\Iblock\ElementTable читает через ORM базовые поля элементов любых инфоблоков — название, активность, период и связи с инфоблоком и разделами; запись через add, update и delete заблокирована.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Iblock`

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Класс `ElementTable` — ORM-класс таблицы элементов инфоблоков. Одна запись — элемент инфоблока с названием, описаниями, активностью, периодом активности и привязкой к разделам. Класс читает базовые поля элементов всех инфоблоков, поэтому в каждом запросе указывайте условие по полю `IBLOCK_ID`. Свойств элементов в классе нет.

## Когда использовать

Используйте класс, чтобы читать элементы через ORM, если код не привязан к одному инфоблоку.

- Читаете базовые поля элементов нескольких инфоблоков запросом ORM без проверки прав пользователя.
- Получаете название раздела элемента через связь `IBLOCK_SECTION`.
- Отбираете элементы по активности и периоду активности.

Для элементов одного инфоблока и их свойств используйте ORM-класс `Element{ApiCode}Table`: его создает метод [IblockTable::compileEntity](../iblock-table/compile-entity.md), он добавляет свойства инфоблока и сам ограничивает запросы своим инфоблоком. Различия описаны в статье [Выборка элементов инфоблока](../../../modules/iblocks/element-queries.md).

Для записи элементов используйте классический API `CIBlockElement`. Методы `add()`, `update()` и `delete()` класса `ElementTable` возвращают результат с ошибкой.

ORM-запрос не проверяет права пользователя. Список элементов с учетом прав возвращает классический метод [CIBlockElement::GetList()](../ciblock-element/get-list.md).

## Поля {#fields}

Карта полей из `getMap()` описывает элемент инфоблока. В колонке «Тип» указан класс поля ORM. Обязательность, длина и значение по умолчанию приведены по карте. Подробнее о полях — в статье [Схема работы инфоблоков и основные объекты](../../../modules/iblocks/architecture.md).

### Основные поля

Поля задают идентификатор элемента, принадлежность к инфоблоку и разделу, название, коды и активность.

| Поле | Тип | Описание |
| --- | --- | --- |
| `ID` | `IntegerField` | Идентификатор элемента. Первичный ключ, значение назначается автоматически |
| `IBLOCK_ID` | `IntegerField` | Идентификатор инфоблока. Обязательное поле |
| `IBLOCK_SECTION_ID` | `IntegerField` | Основной раздел элемента. Остальные привязки элемента к разделам хранит [SectionElementTable](../section-element-table/index.md) |
| `IN_SECTIONS` | `BooleanField` | Признак привязки элемента к разделам, `Y` или `N` |
| `NAME` | `StringField` | Название элемента. Обязательное поле, не длиннее 255 символов |
| `CODE` | `StringField` | Символьный код элемента, не длиннее 255 символов |
| `XML_ID` | `StringField` | Внешний код для обмена с другими системами, не длиннее 255 символов |
| `TMP_ID` | `StringField` | Временный код, не длиннее 40 символов |
| `SORT` | `IntegerField` | Порядок сортировки элемента. По умолчанию — `500` |
| `ACTIVE` | `BooleanField` | Активность элемента, `Y` или `N`. По умолчанию — `Y` |
| `ACTIVE_FROM` | `DatetimeField` | Дата и время начала активности элемента |
| `ACTIVE_TO` | `DatetimeField` | Дата и время окончания активности элемента |

### Описания, изображения и поиск

Поля хранят текст анонса и детальное описание, идентификаторы изображений, теги и данные поиска.

| Поле | Тип | Описание |
| --- | --- | --- |
| `PREVIEW_TEXT` | `TextField` | Текст анонса элемента |
| `PREVIEW_TEXT_TYPE` | `EnumField` | Формат текста анонса, `text` или `html`. По умолчанию — `text`. Значения задают константы `TYPE_TEXT` и `TYPE_HTML` |
| `DETAIL_TEXT` | `TextField` | Детальное описание элемента |
| `DETAIL_TEXT_TYPE` | `EnumField` | Формат детального текста, `text` или `html`. По умолчанию — `text`. Значения задают константы `TYPE_TEXT` и `TYPE_HTML` |
| `SEARCHABLE_CONTENT` | `TextField` | Текст для поиска по элементу |
| `PREVIEW_PICTURE` | `IntegerField` | Идентификатор файла картинки анонса |
| `DETAIL_PICTURE` | `IntegerField` | Идентификатор файла детальной картинки |
| `TAGS` | `StringField` | Теги элемента, не длиннее 255 символов |
| `SHOW_COUNTER` | `IntegerField` | Количество просмотров элемента. По умолчанию — `0` |
| `SHOW_COUNTER_START` | `DatetimeField` | Дата и время первого просмотра элемента |

### Авторы и даты

Поля показывают, кто и когда создал и изменил элемент.

| Поле | Тип | Описание |
| --- | --- | --- |
| `TIMESTAMP_X` | `DatetimeField` | Дата и время последнего изменения элемента. По умолчанию — текущие дата и время |
| `DATE_CREATE` | `DatetimeField` | Дата и время создания элемента. По умолчанию — текущие дата и время |
| `CREATED_BY` | `IntegerField` | Идентификатор пользователя, создавшего элемент |
| `MODIFIED_BY` | `IntegerField` | Идентификатор пользователя, изменившего элемент последним |

### Документооборот

Поля хранят статус элемента в документообороте, привязку к исходному элементу и данные блокировки.

| Поле | Тип | Описание |
| --- | --- | --- |
| `WF_STATUS_ID` | `IntegerField` | Идентификатор статуса элемента в документообороте |
| `WF_PARENT_ELEMENT_ID` | `IntegerField` | Идентификатор исходного элемента у копии из истории документооборота |
| `WF_NEW` | `EnumField` | Признак черновика в документообороте, значения `N` и `Y` |
| `WF_LOCKED_BY` | `IntegerField` | Идентификатор пользователя, который заблокировал элемент |
| `WF_DATE_LOCK` | `DatetimeField` | Дата и время блокировки элемента |
| `WF_COMMENTS` | `TextField` | Комментарий документооборота |

### Связи

Связи присоединяют связанные записи в том же запросе. Чтобы получить связь, укажите ее в `select`.

| Поле | Связанный ORM-класс | Описание |
| --- | --- | --- |
| `IBLOCK` | [IblockTable](../iblock-table/index.md) | Инфоблок элемента, связь по полю `IBLOCK_ID` |
| `IBLOCK_SECTION` | [SectionTable](../section-table/index.md) | Основной раздел элемента, связь по полю `IBLOCK_SECTION_ID` |
| `WF_PARENT_ELEMENT` | `ElementTable` | Исходный элемент у копии из истории документооборота, связь по полю `WF_PARENT_ELEMENT_ID` |
| `CREATED_BY_USER` | [UserTable](../../main/user-table/index.md) | Пользователь, создавший элемент, связь по полю `CREATED_BY` |
| `MODIFIED_BY_USER` | [UserTable](../../main/user-table/index.md) | Пользователь, изменивший элемент последним, связь по полю `MODIFIED_BY` |
| `WF_LOCKED_BY_USER` | [UserTable](../../main/user-table/index.md) | Пользователь, который заблокировал элемент, связь по полю `WF_LOCKED_BY` |

## Константы

Константы задают значения полей `PREVIEW_TEXT_TYPE` и `DETAIL_TEXT_TYPE`.

| Константа | Значение | Описание |
| --- | --- | --- |
| `TYPE_TEXT` | `'text'` | Текст анонса или детального описания хранится как обычный текст |
| `TYPE_HTML` | `'html'` | Текст анонса или детального описания хранится как HTML-код |

## Условия публичной выборки {#public-query}

Запрос возвращает все элементы, которые подходят под фильтр, в том числе неактивные, с истекшим периодом активности и копии документооборота.

- Не проверяет поле `ACTIVE`.
- Не учитывает период `ACTIVE_FROM`–`ACTIVE_TO`.
- Не исключает копии документооборота с `WF_STATUS_ID` и `WF_PARENT_ELEMENT_ID`.

Условия для публичной страницы собраны в разделе [Учесть, что отбирает ORM-запрос](../../../modules/iblocks/elements.md#orm-query-scope).

## Наследование

Класс наследует [Bitrix\Main\ORM\Data\DataManager](../../main/orm/data/data-manager/index.md). Описание таблицы и карты полей задают методы `getTableName` и `getMap`.

### Реализация методов базового класса

| Метод | Особенность реализации |
| --- | --- |
| [add](../../main/orm/data/data-manager/add.md) | Возвращает `Bitrix\Main\ORM\Data\AddResult` с ошибкой и не записывает строку. Для добавления элемента используйте [CIBlockElement::Add()](../ciblock-element/add.md) |
| [update](../../main/orm/data/data-manager/update.md) | Возвращает `Bitrix\Main\ORM\Data\UpdateResult` с ошибкой и не меняет строку. Для изменения элемента используйте [CIBlockElement::Update()](../ciblock-element/update.md) |
| [delete](../../main/orm/data/data-manager/delete.md) | Возвращает `Bitrix\Main\ORM\Data\DeleteResult` с ошибкой и не удаляет строку. Для удаления элемента используйте [CIBlockElement::Delete()](../ciblock-element/delete.md) |

Методы `save` и `delete` объекта ORM вызывают методы из таблицы и возвращают результат с ошибкой.

{% note warning "" %}

Не используйте для записи элементов методы [addMulti](../../main/orm/data/data-manager/add-multi.md), [updateMulti](../../main/orm/data/data-manager/update-multi.md) и `save` коллекции объектов ORM. Класс `ElementTable` не переопределяет `addMulti` и `updateMulti`, поэтому они меняют строки таблицы `b_iblock_element` в обход проверок и действий `CIBlockElement`. Метод `save` коллекции вызывает эти же два метода. `addMulti` и `updateMulti` не сбрасывают тегированный кеш инфоблока и не обновляют поиск.

{% endnote %}

### Унаследованные методы

Методы выборки `getList`, `getByPrimary`, `getById`, `getRow`, `getCount`, `query` и методы работы с объектами `createObject`, `wakeUpObject` работают как в классе [DataManager](../../main/orm/data/data-manager/index.md).

## Примеры

Временный инфоблок создают только второй и третий примеры. Они удаляют его в блоке `finally`. Первый пример читает элементы инфоблока `1` «Новости».

### Прочитать активные элементы инфоблока

Код выбирает активные элементы инфоблока по сортировке и выводит название и символьный код:

```php
<?php
use Bitrix\Iblock\ElementTable;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$iblockId = 1;

$elements = ElementTable::getList([
    'select' => ['ID', 'NAME', 'CODE'],
    'filter' => ['=IBLOCK_ID' => $iblockId, '=ACTIVE' => 'Y'],
    'order' => ['SORT' => 'ASC', 'ID' => 'ASC'],
    'limit' => 3,
])->fetchAll();

foreach ($elements as $row)
{
    echo 'Элемент: ', $row['NAME'], ', код: ', $row['CODE'], PHP_EOL;
}
```

Например:

```text
Элемент: Форум производителей одежды в России, код: forum_of_producers_of_clothes_in_russia
Элемент: Международная выставка одежды Salon De Fashion, код: exhibition_salon_de_fashion
Элемент: Новое веяние в одежде - получено прочное водостойкое соединение, код: waterproof_connection
```

### Получить название раздела элемента

Код выбирает элемент по символьному коду и получает название его основного раздела через связь `IBLOCK_SECTION`. Поле `IBLOCK_SECTION_ID` хранит только основной раздел, остальные привязки элемента к разделам находятся в `SectionElementTable`:

```php
<?php
use Bitrix\Iblock\ElementTable;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$type = new CIBlockType();
$typeId = 'demo_element_section';
$iblock = new CIBlock();
$iblockId = 0;

try
{
    $type->Add([
        'ID' => $typeId,
        'SECTIONS' => 'Y',
        'LANG' => ['ru' => ['NAME' => 'Демонстрационный тип', 'SECTION_NAME' => 'Разделы', 'ELEMENT_NAME' => 'Элементы']],
    ]);

    $iblockId = (int)$iblock->Add([
        'NAME' => 'Демонстрационный инфоблок',
        'CODE' => 'demo_element_section',
        'IBLOCK_TYPE_ID' => $typeId,
        'SITE_ID' => 's1',
        'WORKFLOW' => 'N',
    ]);

    $section = new CIBlockSection();
    $sectionId = (int)$section->Add(['IBLOCK_ID' => $iblockId, 'NAME' => 'Одежда', 'ACTIVE' => 'Y']);

    $element = new CIBlockElement();
    $element->Add([
        'IBLOCK_ID' => $iblockId,
        'IBLOCK_SECTION_ID' => $sectionId,
        'NAME' => 'Зимняя коллекция',
        'CODE' => 'winter-collection',
        'ACTIVE' => 'Y',
    ]);

    $row = ElementTable::getList([
        'select' => ['NAME', 'SECTION_NAME' => 'IBLOCK_SECTION.NAME'],
        'filter' => ['=IBLOCK_ID' => $iblockId, '=CODE' => 'winter-collection'],
    ])->fetch();

    echo 'Элемент: ', $row['NAME'], PHP_EOL;
    echo 'Раздел: ', $row['SECTION_NAME'], PHP_EOL;
}
finally
{
    if ($iblockId > 0)
    {
        CIBlock::Delete($iblockId);
    }
    CIBlockType::Delete($typeId);
}
```

Код выведет:

```text
Элемент: Зимняя коллекция
Раздел: Одежда
```

### Учесть период активности

Код добавляет к выборке условия по периоду активности: начало периода не позже текущего момента или не задано, конец периода не раньше текущего момента или не задан. Запрос также отбирает только активные элементы:

```php
<?php
use Bitrix\Iblock\ElementTable;
use Bitrix\Main\Loader;
use Bitrix\Main\ORM\Query\Query;
use Bitrix\Main\Type\DateTime;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$type = new CIBlockType();
$typeId = 'demo_element_period';
$iblock = new CIBlock();
$iblockId = 0;

try
{
    $type->Add([
        'ID' => $typeId,
        'SECTIONS' => 'Y',
        'LANG' => ['ru' => ['NAME' => 'Демонстрационный тип', 'SECTION_NAME' => 'Разделы', 'ELEMENT_NAME' => 'Элементы']],
    ]);

    $iblockId = (int)$iblock->Add([
        'NAME' => 'Демонстрационный инфоблок',
        'CODE' => 'demo_element_period',
        'IBLOCK_TYPE_ID' => $typeId,
        'SITE_ID' => 's1',
        'WORKFLOW' => 'N',
    ]);

    $element = new CIBlockElement();
    $element->Add([
        'IBLOCK_ID' => $iblockId,
        'NAME' => 'Зимняя коллекция',
        'ACTIVE' => 'Y',
        'ACTIVE_FROM' => (new DateTime())->add('-1 month')->toString(),
        'ACTIVE_TO' => (new DateTime())->add('+1 month')->toString(),
    ]);
    $element->Add([
        'IBLOCK_ID' => $iblockId,
        'NAME' => 'Летняя коллекция',
        'ACTIVE' => 'Y',
        'ACTIVE_FROM' => (new DateTime())->add('-3 months')->toString(),
        'ACTIVE_TO' => (new DateTime())->add('-1 day')->toString(),
    ]);
    $element->Add(['IBLOCK_ID' => $iblockId, 'NAME' => 'Весенняя коллекция', 'ACTIVE' => 'Y']);
    $element->Add([
        'IBLOCK_ID' => $iblockId,
        'NAME' => 'Распродажа',
        'ACTIVE' => 'N',
        'ACTIVE_FROM' => (new DateTime())->add('-1 month')->toString(),
        'ACTIVE_TO' => (new DateTime())->add('+1 month')->toString(),
    ]);

    $now = new DateTime();

    $elements = ElementTable::query()
        ->setSelect(['ID', 'NAME'])
        ->where('IBLOCK_ID', $iblockId)
        ->where('ACTIVE', 'Y')
        ->where(Query::filter()
            ->logic('or')
            ->whereNull('ACTIVE_FROM')
            ->where('ACTIVE_FROM', '<=', $now)
        )
        ->where(Query::filter()
            ->logic('or')
            ->whereNull('ACTIVE_TO')
            ->where('ACTIVE_TO', '>=', $now)
        )
        ->setOrder(['ID' => 'ASC'])
        ->fetchAll();

    foreach ($elements as $row)
    {
        echo 'Элемент: ', $row['NAME'], PHP_EOL;
    }
}
finally
{
    if ($iblockId > 0)
    {
        CIBlock::Delete($iblockId);
    }
    CIBlockType::Delete($typeId);
}
```

Код выведет:

```text
Элемент: Зимняя коллекция
Элемент: Весенняя коллекция
```

## Смотрите также

- [Работа с элементами инфоблока](../../../modules/iblocks/elements.md)
- [Выборка элементов инфоблока](../../../modules/iblocks/element-queries.md)
- [Схема работы инфоблоков и основные объекты](../../../modules/iblocks/architecture.md)
- [Как выбрать API инфоблоков](../../../modules/iblocks/api.md)
- [DataManager](../../main/orm/data/data-manager/index.md)
- [IblockTable](../iblock-table/index.md)
- [SectionTable](../section-table/index.md)
- [CIBlockElement](../ciblock-element/index.md)
- [CIBlockElement::GetList()](../ciblock-element/get-list.md)
