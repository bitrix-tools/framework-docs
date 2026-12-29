---
title: Получить список элементов CIBlockElement::GetList
description: 'Метод CIBlockElement::GetList возвращает элементы по фильтру, сортировке и выборке полей. Префиксы операций, ключи фильтра, свойства, проверка прав, навигация и три режима группировки.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

{% note warning "" %}

В новом коде список элементов читают через ORM-класс `Element{ApiCode}Table::query()`, если не нужна проверка прав. Для этого задайте инфоблоку символьный код API.

`GetList` остается нужным, когда требуется проверка прав текущего пользователя, отбор по правам или работа со свойствами, которых нет в ORM-выборке. Способы чтения сравнены в разделе [Заменить CIBlockElement::GetList()](../../../modules/iblocks/element-queries.md#classic-getlist-replacements).

{% endnote %}

Метод `CIBlockElement::GetList` возвращает элементы инфоблока по фильтру, сортировке и выборке полей. Это основной метод чтения элементов классического API.

Сигнатура метода в классе `CIBlockElement`:

```php
public static function GetList(
    $arOrder = array("SORT" => "ASC"),
    $arFilter = array(),
    $arGroupBy = false,
    $arNavStartParams = false,
    $arSelectFields = array()
)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| arOrder | `array` | Задает [сортировку](#order). По умолчанию — `["SORT" => "ASC"]` |
| arFilter | `array` | Задает [фильтр](#filter). По умолчанию — пустой массив, тогда метод возвращает все элементы |
| arGroupBy | `array`, `bool` | Задает [группировку](#group). Значение `false` — без группировки |
| arNavStartParams | `array`, `bool` | Задает [навигацию](#navigation). Значение `false` — вернуть все строки |
| arSelectFields | `array` | Задает [поля выборки](#select). По умолчанию — пустой массив, тогда метод выбирает все поля элемента без свойств |

### Сортировка {#order}

Сортировку задают массивом вида `['поле' => 'направление']`. Направление `ASC` и `asc` равнозначны, метод приводит его к одному регистру.

Список полей сортировки не совпадает с [полями выборки](#select): у сортировки он свой.

| Поле | Описание |
| --- | --- |
| `ID` | `ID` элемента |
| `NAME`, `CODE`, `XML_ID`, `TAGS` | Название, символьный код, внешний код, теги |
| `SORT` | Индекс сортировки |
| `ACTIVE`, `ACTIVE_FROM`, `ACTIVE_TO`, `STATUS` | Активность, даты активности, статус документа |
| `TIMESTAMP_X`, `CREATED`, `CREATED_DATE` | Дата изменения, дата создания, дата создания без времени |
| `CREATED_BY`, `MODIFIED_BY` | Автор и автор изменения |
| `IBLOCK_ID`, `IBLOCK_SECTION_ID` | Инфоблок и основной раздел элемента |
| `SHOW_COUNTER`, `SHOW_COUNTER_START`, `SHOWS` | Счетчик просмотров, дата начала подсчета, число показов |
| `HAS_PREVIEW_PICTURE`, `HAS_DETAIL_PICTURE` | Наличие картинки анонса и детальной |
| `RATING_TOTAL_VALUE` | Суммарный рейтинг |
| `RAND` | Случайный порядок |
| `CNT` | Число элементов в группе, действует при группировке |
| `PROPERTY_<код>`, `PROPERTYSORT_<код>` | Значение и индекс сортировки значения свойства |

По полям связанного элемента сортируют ключом `PROPERTY_<код>.<поле>`, подробности — в разделе [Связанные элементы](#linked).

Неизвестное поле метод молча заменяет на `ID` и сортирует по нему. Ошибки при этом нет.

В ключ `ID` можно передать массив, например `['ID' => [6, 4, 5]]`. Тогда элементы идут в порядке массива. Тот же массив передайте в фильтр: без него метод вернет и остальные элементы, причем раньше перечисленных.

Кроме `asc` и `desc`, направление принимает значения `nulls,asc`, `asc,nulls`, `nulls,desc` и `desc,nulls`. Первое слово задает, где окажутся пустые значения: в начале или в конце выборки.

### Фильтр {#filter}

Фильтр задают массивом вида `['ключ' => 'значение']`. Условия метод объединяет через И. Объединение через ИЛИ описано в разделе [Логика фильтра](#filter-logic).

Префикс операции ставится перед ключом. Без префикса строковый ключ ищет по шаблону `LIKE`, а число и флаг сравнивает точно. Символы `%` и `_` в шаблоне `LIKE` работают как маска.

#### Префиксы операций {#prefixes}

| Префикс | Операция |
| --- | --- |
| без префикса | Совпадение: для строк — по шаблону `LIKE`, для чисел — точное |
| `=` | Точное совпадение |
| `!=` | Не совпадает |
| `!` | Отрицание операции по умолчанию: не равно, для строк — не подходит под шаблон |
| `%` | Поиск подстроки |
| `!%` | Подстрока не встречается |
| `><` | Между двумя значениями |
| `!><` | Вне диапазона |
| `>`, `<`, `>=`, `<=` | Сравнение |
| `?` | Логический запрос по нескольким словам |
| `*`, `*=`, `*%` | Полнотекстовый поиск: частичное совпадение, точное, по шаблону |

Префикс `?` передает значение на обработку логическому поиску: строка вида `'штаны || туфли'` отбирает элементы, где встречается хотя бы одно из слов. Префикс работает не у каждого ключа, ниже он указан в колонке сравнения.

#### Поля элемента {#filter-element}

| Ключ | Сравнение | Описание |
| --- | --- | --- |
| `ID` | точное, диапазон | Отбирает по `ID` элемента |
| `NAME` | LIKE | Отбирает по названию |
| `CODE` | LIKE | Отбирает по символьному коду |
| `XML_ID`, `EXTERNAL_ID` | LIKE | Отбирает по внешнему коду |
| `TAGS` | LIKE | Отбирает по тегам |
| `DETAIL_TEXT` | LIKE | Отбирает по детальному тексту |
| `PREVIEW_TEXT` | LIKE | Отбирает по тексту анонса |
| `DETAIL_TEXT_TYPE`, `PREVIEW_TEXT_TYPE` | точное | Отбирает по типу текста, например `text` или `html` |
| `ACTIVE` | точное | Отбирает активные — `Y` или неактивные — `N` |
| `SORT` | точное, диапазон | Отбирает по индексу сортировки |
| `SHOW_COUNTER` | точное, диапазон | Отбирает по счетчику просмотров |
| `CREATED_BY`, `MODIFIED_BY` | точное, диапазон | Отбирает по автору и автору изменения |
| `CREATED_USER_ID`, `MODIFIED_USER_ID` | точное | Синонимы `CREATED_BY` и `MODIFIED_BY` |
| `PREVIEW_PICTURE`, `DETAIL_PICTURE` | точное | Отбирает по `ID` картинки |
| `ID_ABOVE`, `ID_LESS` | диапазон | Отбирает элементы с `ID` больше или меньше значения |
| `TMP_ID` | LIKE | Отбирает по временному идентификатору |
| `SEARCHABLE_CONTENT` | LIKE, полнотекстовый | Отбирает по поисковому содержимому |
| `WF_COMMENTS` | LIKE | Отбирает по комментариям документооборота |

#### Инфоблок {#filter-iblock}

| Ключ | Сравнение | Описание |
| --- | --- | --- |
| `IBLOCK_ID` | точное | Отбирает по `ID` инфоблока. Пустое значение снимает отбор по инфоблоку |
| `IBLOCK_TYPE` | LIKE | Отбирает по типу инфоблока |
| `IBLOCK_CODE` | LIKE | Отбирает по символьному коду инфоблока |
| `IBLOCK_ACTIVE` | точное | Отбирает по активности инфоблока |
| `LID`, `SITE_ID`, `IBLOCK_LID`, `IBLOCK_SITE_ID` | точное | Отбирает по сайту, к которому привязан инфоблок |

#### Разделы {#filter-section}

| Ключ | Сравнение | Описание |
| --- | --- | --- |
| `SECTION_ID` | точное | Отбирает по разделу. Значение `0` — элементы вне разделов |
| `IBLOCK_SECTION_ID` | точное | Отбирает по основному разделу элемента |
| `SECTION_CODE` | точное | Отбирает по символьному коду раздела |
| `SUBSECTION` | — | Отбирает по разделу вместе с подразделами |
| `SECTION_ACTIVE` | — | Отбирает элементы активных разделов. Значение не читается |
| `SECTION_GLOBAL_ACTIVE` | — | Отбирает элементы разделов, активных с учетом родителей. Значение не читается |
| `INCLUDE_SUBSECTIONS` | — | Значение `Y` добавляет подразделы выбранного раздела |
| `SECTION_SCOPE` | — | Уточняет, какие привязки учитывать: `IBLOCK` — только привязки к разделам инфоблока, `PROPERTY` — привязки через свойства, `PROPERTY_<ID>` — через свойство с указанным `ID` |

`SECTION_ACTIVE` и `SECTION_GLOBAL_ACTIVE` срабатывают при любом непустом значении, даже при `N`. Префикс у них не читается: `!SECTION_ACTIVE` отбирает так же, как `SECTION_ACTIVE`.

#### Даты и активность {#filter-date}

| Ключ | Сравнение | Описание |
| --- | --- | --- |
| `ACTIVE_FROM` | `!`, без префикса | Отбирает элементы, у которых дата начала активности не меньше значения или пустая |
| `ACTIVE_TO` | `!`, без префикса | Отбирает элементы, у которых дата окончания активности не больше значения или пустая |
| `DATE_ACTIVE_FROM`, `DATE_ACTIVE_TO` | диапазон | Сравнивает даты активности с учетом префикса |
| `ACTIVE_DATE` | `!` | Отбирает элементы, активные на текущую дату. Подходит любое непустое значение |
| `DATE_CREATE` | диапазон | Отбирает по дате создания |
| `TIMESTAMP_X` | диапазон | Отбирает по дате изменения |
| `DATE_MODIFY_FROM` | `!`, без префикса | Отбирает элементы, у которых дата изменения не раньше значения или пустая |
| `DATE_MODIFY_TO` | `!`, без префикса | Отбирает элементы, у которых дата изменения не позже значения или пустая |
| `SHOW_COUNTER_START` | диапазон | Отбирает по дате начала подсчета просмотров |

`ACTIVE_FROM` и `DATE_ACTIVE_FROM` в фильтре — разные условия. `ACTIVE_FROM` и `ACTIVE_TO` сравнивают даты активности с особенным правилом: пустая дата подходит всегда, а из префиксов учитывается только `!`. `DATE_ACTIVE_FROM` и `DATE_ACTIVE_TO` сравнивают даты с любым префиксом как обычные поля. Например, `'>=ACTIVE_FROM'` вернет все элементы, у которых дата начала пустая или не раньше значения, а `'>=DATE_ACTIVE_FROM'` — только элементы с заполненной датой.

`ACTIVE_DATE` срабатывает при любом непустом значении, даже при `N`. Обратный отбор задает префикс `!`.

#### Свойства {#filter-property}

| Ключ | Сравнение | Описание |
| --- | --- | --- |
| `PROPERTY_<код>` | точное по `ID` варианта, LIKE для строки | Отбирает по значению свойства. У свойства-списка сравнивает `ID` варианта |
| `PROPERTY_<код>_VALUE` | точное | Отбирает по тексту варианта свойства-списка. У свойств других типов не работает |
| `!PROPERTY_<код>` | точное | Значение `false` отбирает элементы с заполненным свойством |
| `PROPERTY_<код>` с префиксом операции | по операции | Отбирает по значению свойства с операцией, например `>=PROPERTY_PRICE` |

Значение `false` в самом ключе `PROPERTY_<код>` отбирает элементы с незаполненным свойством. Если у свойства несколько значений, передайте массив: подойдет любое из них. По полям связанного элемента отбирают ключом `PROPERTY_<код>.<поле>`, подробности — в разделе [Связанные элементы](#linked).

Ключ `PROPERTY_<код>_VALUE` понимает только свойства-списки. У строкового свойства, например `PROPERTY_ARTNUMBER_VALUE`, условие молча исчезает: метод возвращает все элементы, как будто ключа в фильтре не было. Для остальных типов отбирайте ключом `PROPERTY_<код>`.

Ключ `PROPERTY_<код>` работает и без `IBLOCK_ID`, и с несколькими инфоблоками. Без инфоблока в фильтре код может совпасть со свойством другого инфоблока, поэтому `IBLOCK_ID` лучше передавать всегда.

#### Права {#filter-permissions}

| Ключ | Сравнение | Описание |
| --- | --- | --- |
| `CHECK_PERMISSIONS` | точное | Значение `Y` включает проверку прав |
| `MIN_PERMISSION` | точное | Задает порог права, по умолчанию — право на чтение |
| `PERMISSIONS_BY` | точное | Задает `ID` пользователя, для которого проверяют права |

Если в фильтре один инфоблок с простыми правами и прав не хватает, метод сразу возвращает пустой объект `CIBlockResult`. Так же он поступает для неактивного инфоблока вне административного раздела, когда полного доступа нет.

#### Документооборот {#filter-workflow}

| Ключ | Сравнение | Описание |
| --- | --- | --- |
| `SHOW_HISTORY` | точное | Значение `Y` показывает копии документооборота |
| `SHOW_NEW` | точное | Значение `Y` добавляет новые копии документооборота |
| `WF_STATUS`, `WF_STATUS_ID` | точное | Отбирает по статусу документа |
| `WF_NEW` | точное | Отбирает новые документы |
| `WF_PARENT_ELEMENT_ID` | точное | Отбирает копии по исходному элементу |
| `WF_LOCK_STATUS` | точное | Отбирает по состоянию блокировки |
| `WF_LAST_STATUS_ID` | точное | Отбирает по последнему статусу документа |

`SHOW_HISTORY` показывает копии документооборота только со значением `Y`. С другим значением и без ключа метод возвращает опубликованные элементы.

#### Логика фильтра {#filter-logic}

Ключ `LOGIC` со значением `OR` объединяет условия через ИЛИ вместо И. Его ставят во вложенный массив условий:

```php
[
    'IBLOCK_ID' => 2,
    [
        'LOGIC' => 'OR',
        '=PROPERTY_ARTNUMBER' => '177-77-хх',
        '=PROPERTY_MATERIAL' => 'трикотаж',
    ],
]
```

Такой фильтр отбирает элементы, у которых совпадает хотя бы одно из двух свойств.

На верхнем уровне `LOGIC` объединяет через ИЛИ все условия, включая `IBLOCK_ID`, поэтому отбор по инфоблоку перестает работать: в выборку попадут элементы других инфоблоков.

Вложенный массив с ключом `SUBQUERY` метод заменяет на условие по `ID`, которое строит [SubQuery](sub-query.md). Значение ключа — массив с аргументами `SubQuery`: `FIELD` — поле, по которому строят подзапрос, `FILTER` — фильтр подзапроса:

```php
'SUBQUERY' => [
    'FIELD' => 'PROPERTY_CML2_LINK',
    'FILTER' => ['IBLOCK_ID' => 3, 'ACTIVE' => 'Y'],
],
```

### Поля выборки {#select}

Поля выборки задают списком имен. Без параметра метод выбирает все поля элемента без свойств.

Поля элемента:

| Поле | Описание |
| --- | --- |
| `ID`, `NAME`, `CODE`, `XML_ID`, `EXTERNAL_ID`, `TAGS`, `TMP_ID` | Идентификаторы, название, символьный код, теги |
| `ACTIVE`, `ACTIVE_FROM`, `ACTIVE_TO`, `DATE_ACTIVE_FROM`, `DATE_ACTIVE_TO` | Активность и ее даты |
| `SORT`, `TIMESTAMP_X`, `TIMESTAMP_X_UNIX`, `DATE_CREATE`, `DATE_CREATE_UNIX` | Сортировка и даты |
| `CREATED_BY`, `MODIFIED_BY`, `USER_NAME`, `CREATED_USER_NAME` | Авторы и их имена |
| `PREVIEW_TEXT`, `PREVIEW_TEXT_TYPE`, `PREVIEW_PICTURE` | Анонс |
| `DETAIL_TEXT`, `DETAIL_TEXT_TYPE`, `DETAIL_PICTURE` | Детальный текст и картинка |
| `IBLOCK_ID`, `IBLOCK_SECTION_ID`, `IN_SECTIONS` | Инфоблок и раздел |
| `SHOW_COUNTER`, `SHOW_COUNTER_START`, `SEARCHABLE_CONTENT` | Просмотры и поисковое содержимое |
| `WF_STATUS_ID`, `WF_PARENT_ELEMENT_ID`, `WF_NEW`, `WF_COMMENTS`, `WF_LOCKED_BY`, `WF_DATE_LOCK`, `LOCK_STATUS`, `BP_PUBLISHED` | Документооборот |

Поля инфоблока:

| Поле | Описание |
| --- | --- |
| `IBLOCK_CODE`, `IBLOCK_NAME`, `IBLOCK_TYPE_ID`, `IBLOCK_EXTERNAL_ID` | Код, название, тип и внешний код инфоблока |
| `LID`, `LANG_DIR` | Сайт инфоблока и его каталог |
| `DETAIL_PAGE_URL`, `LIST_PAGE_URL`, `CANONICAL_PAGE_URL` | Шаблоны адресов страниц |

Свойство выбирают ключом `PROPERTY_<код>`, его значение приходит в поле `PROPERTY_<код>_VALUE`. Для множественного свойства в общей таблице метод возвращает строку на каждое значение.

Ключ свойства добавляет в строку поле `PROPERTY_<код>_VALUE_ID` с `ID` значения. Если свойство — список, добавляется второе поле `PROPERTY_<код>_ENUM_ID` с `ID` варианта. У свойств других типов второго поля нет: у строкового свойства в строке только `PROPERTY_<код>_VALUE` и `PROPERTY_<код>_VALUE_ID`. Текст значения лежит в `PROPERTY_<код>_VALUE`.

Ключ `PROPERTY_*` добавляет в строку сразу все свойства. Он требует, чтобы в фильтре был ровно один инфоблок, и работает только при версии хранения свойств 2. При версии 1 ключ ничего не добавляет в строку `Fetch()`.

### Связанные элементы {#linked}

Свойство типа «Привязка к элементам» дает доступ к полям связанного элемента. Ключ строят из кода свойства, точки и имени поля связанного элемента: `PROPERTY_<код>.<поле>` в фильтре и сортировке, `PROPERTY_<код>_<поле>` в результате. Свойство связанного элемента выбирают ключом `PROPERTY_<код>.PROPERTY_<код2>` и получают в поле `PROPERTY_<код>_PROPERTY_<код2>_VALUE`.

В фильтре, сортировке и выборке работают разные наборы полей связанного элемента.

| Где | Поля связанного элемента |
| --- | --- |
| Выборка | `ID`, `NAME`, `CODE`, `XML_ID`, `TAGS`, `SORT`, `ACTIVE`, `ACTIVE_FROM`, `ACTIVE_TO`, `TIMESTAMP_X`, `DATE_CREATE`, `CREATED_BY`, `MODIFIED_BY`, `IBLOCK_ID`, `IBLOCK_SECTION_ID`, `PREVIEW_TEXT`, `PREVIEW_TEXT_TYPE`, `PREVIEW_PICTURE`, `DETAIL_TEXT`, `DETAIL_TEXT_TYPE`, `DETAIL_PICTURE`, `SHOW_COUNTER`, `SHOW_COUNTER_START`, `IBLOCK_TYPE_ID`, `IBLOCK_CODE`, `IBLOCK_NAME`, `IBLOCK_EXTERNAL_ID`, `DETAIL_PAGE_URL`, `LIST_PAGE_URL`, `PROPERTY_<код2>` |
| Сортировка | `ID`, `NAME`, `CODE`, `XML_ID`, `TAGS`, `SORT`, `ACTIVE`, `ACTIVE_FROM`, `ACTIVE_TO`, `TIMESTAMP_X`, `CREATED`, `CREATED_DATE`, `CREATED_BY`, `MODIFIED_BY`, `IBLOCK_ID`, `SHOW_COUNTER`, `SHOW_COUNTER_START`, `STATUS`, `PROPERTY_<код2>` |
| Фильтр | `ID`, `NAME`, `CODE`, `XML_ID`, `TAGS`, `SORT`, `ACTIVE`, `ACTIVE_FROM`, `ACTIVE_TO`, `DATE_ACTIVE_FROM`, `DATE_ACTIVE_TO`, `ACTIVE_DATE`, `TIMESTAMP_X`, `DATE_CREATE`, `CREATED_BY`, `MODIFIED_BY`, `PREVIEW_TEXT`, `PREVIEW_TEXT_TYPE`, `DETAIL_TEXT`, `DETAIL_TEXT_TYPE`, `PREVIEW_PICTURE`, `DETAIL_PICTURE`, `IBLOCK_ID`, `SHOW_COUNTER`, `SHOW_COUNTER_START` |

Фильтр не понимает полей `PROPERTY_<код>.PROPERTY_<код2>` и `PROPERTY_<код>.IBLOCK_SECTION_ID`: таких полей в списке фильтра нет, поэтому условие молча исчезает, а метод возвращает все элементы, как будто ключа в фильтре не было. Поля `PROPERTY_<код>.<поле>` из таблицы выше в фильтре работают.

Чтобы отобрать элементы по свойству связанного элемента, сделайте два запроса: сначала найдите `ID` связанных элементов, затем передайте этот массив в ключ `PROPERTY_<код>`. Второй запрос выполняйте, только если массив не пуст: пустой массив снимает условие, и метод вернет все элементы.

```php
$goods = CIBlockElement::GetList(
    [],
    ['IBLOCK_ID' => 2, '=PROPERTY_ARTNUMBER' => '177-77-хх'],
    false,
    false,
    ['ID']
);

$goodIds = [];
while ($good = $goods->Fetch())
{
    $goodIds[] = (int)$good['ID'];
}

if (!$goodIds)
{
    echo 'Товары не найдены', PHP_EOL;

    return;
}

$offers = CIBlockElement::GetList(
    [],
    ['IBLOCK_ID' => 3, 'PROPERTY_CML2_LINK' => $goodIds],
    false,
    false,
    ['ID', 'NAME']
);
```

Неизвестное поле метод молча пропускает. Ключ `PROPERTY_CML2_LINK.NOFIELD` в фильтре не дает ошибки и не сужает выборку: возвращаются все элементы.

### Поля торгового каталога {#catalog}

Если установлен модуль `catalog`, в `GetList` работают поля товара, цены и склада. Часть ключей действует во всех трех параметрах, часть — только в фильтре.

| Ключи | Где работают |
| --- | --- |
| `TYPE`, `AVAILABLE`, `QUANTITY`, `WEIGHT` | Фильтр, сортировка, выборка |
| `PRICE_<ID типа цены>`, `CURRENCY_<ID типа цены>` | Фильтр, сортировка, выборка |
| `STORE_AMOUNT_<ID склада>` | Фильтр, сортировка, выборка |
| `PRICE_TYPE`, `PRICE` без номера | Только фильтр |
| `STORE_NUMBER`, `STORE_AMOUNT` без номера | Только фильтр |

В ключах `PRICE_<ID типа цены>` и `CURRENCY_<ID типа цены>` число — это `ID` типа цены из модуля `catalog`, а не индекс элемента в списке. `PRICE_1` обращается к типу цены с `ID` 1, обычно это базовый тип. `ID` типа цены показывает `CCatalogGroup::GetList()`.

Ключи с префиксом `CATALOG_`, например `CATALOG_PRICE_1`, работают для совместимости. В новом коде используйте ключи без префикса.

Какой API каталога выбрать в новом коде, описано в статье [Как выбрать API торгового каталога](../../../modules/catalog/choose-catalog-api.md).

### Группировка {#group}

Параметр `arGroupBy` задает группировку. Режим определяет вид результата.

| Режим | Результат |
| --- | --- |
| `false` | Строки элементов |
| Пустой массив или `true` | Число элементов строкой |
| Массив полей | Строки групп с ключом `CNT` |

С полями в `arGroupBy` параметр `arSelectFields` не действует.

### Навигация {#navigation}

Параметр `arNavStartParams` задает ограничение выборки. Режим определяет способ отбора строк.

| Ключи | Режим |
| --- | --- |
| `nTopCount` и `nOffset` | Первые строки со смещением |
| `nElementID` и `nPageSize` | Соседи элемента. Нужны сортировка и `ID` в выборке, в строке появляется ключ `RANK` |
| `nPageSize` и `iNumPage` | Постраничная навигация по номеру страницы |
| Остальные ключи | Постраничная навигация с параметрами по умолчанию |

`nPageSize` делает дополнительный запрос, чтобы посчитать число страниц. Если страницы не нужны, берите `nTopCount`: одного запроса хватит.

Если `iNumPage` больше числа страниц, метод вернет не пустой список, а другую страницу, обычно первую. С ключом `'checkOutOfRange' => true` такая страница вернется пустой.

Без параметра метод возвращает все строки.

## Возвращаемое значение

Метод возвращает объект `CIBlockResult` или число элементов.

| Результат | Когда возвращается |
| --- | --- |
| `CIBlockResult` | Обычная выборка |
| Число строкой | Пустой массив или `true` в `arGroupBy` |
| `CIBlockResult` вместо числа | Не хватило прав на инфоблок |

Строку результата читают одним из трех способов.

| Способ | Что возвращает |
| --- | --- |
| `Fetch()` | Исходные значения. Перед выводом в HTML их экранируют |
| `GetNext()` | Экранированные значения, исходные лежат в ключах с `~`. Адреса страниц уже собраны |
| `GetNextElement()` | Объект с методами `GetFields()` и `GetProperties()` |

`GetNextElement()` требует `IBLOCK_ID` в выборке. Без него `GetProperties()` вернет пустой массив: метод отбирает свойства по инфоблоку из строки результата, а без `IBLOCK_ID` отбирать не по чему.

`GetProperties()` делает отдельный запрос на каждый элемент. Для списка берите свойства ключами `PROPERTY_<код>` или методом [GetPropertyValuesArray](get-property-values-array.md).

## Особенности

-  По умолчанию права не проверяются. Для проверки передайте `'CHECK_PERMISSIONS' => 'Y'`, порог задайте ключом `MIN_PERMISSION`, пользователя — ключом `PERMISSIONS_BY`.

-  Неизвестный ключ фильтра метод молча пропускает. Так же он пропускает неизвестное свойство в ключе `PROPERTY_<код>`. Условие при этом исчезает, и выборка становится шире задуманной. Проверяйте имена ключей и кодов свойств.

-  Пустое значение в фильтре обычно снимает условие: `''`, `[]` и `null` в ключе `ID` возвращают все элементы, а `false` и `0` не возвращают ни одного. Исключений три. У `SECTION_ID` значения `''` и `null` равны нулю, то есть метод ищет элементы вне разделов, а условие снимает только `[]`. У `PROPERTY_<код>` значение `false` отбирает элементы с незаполненным свойством. У `IBLOCK_ID` пустое значение снимает отбор по инфоблоку, и в выборку попадают элементы всех инфоблоков.

-  При нехватке прав вместо числа метод возвращает объект `CIBlockResult`. Поэтому перед приведением результата к `int` проверьте его тип.

## Примеры

Примеры собраны по задачам: выборка полей, отбор по свойствам и разделам, страницы, связанные элементы, каталог и группировка.

### Получить список элементов

Пример читает три активных элемента новостного инфоблока и сравнивает классический API с ORM.

{% list tabs %}

- Классический API

  ```php
  <?php
  use Bitrix\Main\Loader;

  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  Loader::includeModule('iblock');

  $result = CIBlockElement::GetList(
      ['SORT' => 'ASC', 'ID' => 'ASC'],
      ['IBLOCK_ID' => 1, 'ACTIVE' => 'Y'],
      false,
      ['nTopCount' => 3],
      ['ID', 'NAME']
  );

  while ($element = $result->Fetch())
  {
      echo $element['ID'], ' | ', $element['NAME'], PHP_EOL;
  }
  ```

  Например:

  ```text
  1 | Форум производителей одежды в России
  2 | Международная выставка одежды Salon De Fashion
  3 | Новое веяние в одежде - получено прочное водостойкое соединение
  ```

- D7

  ```php
  <?php
  use Bitrix\Iblock\IblockTable;
  use Bitrix\Main\Loader;

  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  Loader::includeModule('iblock');

  $entity = IblockTable::compileEntity('newsapicode');
  $elementClass = $entity->getDataClass();

  $elements = $elementClass::query()
      ->setSelect(['ID', 'NAME'])
      ->setFilter(['=ACTIVE' => 'Y'])
      ->setOrder(['SORT' => 'ASC', 'ID' => 'ASC'])
      ->setLimit(3)
      ->fetchAll();

  foreach ($elements as $element)
  {
      echo $element['ID'], ' | ', $element['NAME'], PHP_EOL;
  }
  ```

  `compileEntity()` собирает класс элемента по коду API инфоблока.

  Например:

  ```text
  1 | Форум производителей одежды в России
  2 | Международная выставка одежды Salon De Fashion
  3 | Новое веяние в одежде - получено прочное водостойкое соединение
  ```

{% endlist %}

### Отобрать по свойству

Пример отбирает элементы по строковому свойству и по варианту свойства-списка. В выборке приходят значения свойств. Свойство-список в фильтре сравнивает `ID` варианта, поэтому `ID` сначала находят по внешнему коду.

```php
<?php
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$result = CIBlockElement::GetList(
    ['ID' => 'ASC'],
    [
        'IBLOCK_ID' => 2,
        'ACTIVE' => 'Y',
        '=PROPERTY_ARTNUMBER' => '177-77-хх',
    ],
    false,
    false,
    ['ID', 'NAME', 'PROPERTY_ARTNUMBER', 'PROPERTY_MATERIAL']
);

while ($element = $result->Fetch())
{
    echo $element['ID'], ' | ', $element['NAME'], PHP_EOL;
    echo '  артикул: ', $element['PROPERTY_ARTNUMBER_VALUE'], PHP_EOL;
    echo '  материал: ', $element['PROPERTY_MATERIAL_VALUE'], PHP_EOL;
}

$variant = CIBlockPropertyEnum::GetList([], ['IBLOCK_ID' => 2, 'CODE' => 'NEWPRODUCT', 'XML_ID' => 'Y'])->Fetch();
if (!$variant)
{
    throw new RuntimeException('Вариант списка не найден');
}

$newProducts = CIBlockElement::GetList(
    ['ID' => 'ASC'],
    ['IBLOCK_ID' => 2, 'PROPERTY_NEWPRODUCT' => (int)$variant['ID']],
    true
);

echo 'Новинок: ', (int)$newProducts, PHP_EOL;
```

Например:

```text
4 | Штаны Полосатый Рейс
  артикул: 177-77-хх
  материал: трикотаж
Новинок: 3
```

Ту же выборку на ORM строят методами из раздела [Отфильтровать по свойству](../../../modules/iblocks/element-queries.md#filter-by-property).

### Отобрать элементы раздела с подразделами

Пример читает элементы раздела «Обувь» вместе с подразделами. У раздела три подраздела, поэтому с ключом `INCLUDE_SUBSECTIONS` метод возвращает восемь элементов, а без ключа — только элементы самого раздела, один.

```php
<?php
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$filter = [
    'IBLOCK_ID' => 2,
    'SECTION_CODE' => 'shoes',
    'ACTIVE' => 'Y',
];

$result = CIBlockElement::GetList(
    ['ID' => 'ASC'],
    $filter + ['INCLUDE_SUBSECTIONS' => 'Y'],
    false,
    ['nTopCount' => 4],
    ['ID', 'NAME']
);

while ($element = $result->Fetch())
{
    echo $element['ID'], ' | ', $element['NAME'], PHP_EOL;
}

echo 'С подразделами: ', (int)CIBlockElement::GetList([], $filter + ['INCLUDE_SUBSECTIONS' => 'Y'], true), PHP_EOL;
echo 'Без подразделов: ', (int)CIBlockElement::GetList([], $filter, true), PHP_EOL;
```

Например:

```text
29 | Домашние Тапочки Розовый Рай
30 | Домашние Тапочки Любимый Спорт
31 | Туфли Летняя Легкость
32 | Туфли Вечерняя Бабочка
С подразделами: 8
Без подразделов: 1
```

Как отобрать элементы раздела на ORM, описано в разделе [Отфильтровать по разделу](../../../modules/iblocks/element-queries.md#filter-by-section).

### Вывести список по страницам

Пример выводит число страниц и элементы одной страницы.

{% list tabs %}

- Классический API

  ```php
  <?php
  use Bitrix\Main\Loader;

  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  Loader::includeModule('iblock');

  $pageNumber = 2;
  $pageSize = 2;

  $result = CIBlockElement::GetList(
      ['ID' => 'ASC'],
      ['IBLOCK_ID' => 1, 'ACTIVE' => 'Y'],
      false,
      ['nPageSize' => $pageSize, 'iNumPage' => $pageNumber],
      ['ID', 'NAME']
  );

  echo 'Страниц: ', $result->NavPageCount, PHP_EOL;

  while ($element = $result->Fetch())
  {
      echo $element['ID'], ' | ', $element['NAME'], PHP_EOL;
  }
  ```

  Например:

  ```text
  Страниц: 2
  3 | Новое веяние в одежде - получено прочное водостойкое соединение
  ```

- D7

  ```php
  <?php
  use Bitrix\Iblock\IblockTable;
  use Bitrix\Main\Loader;

  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  Loader::includeModule('iblock');

  $pageNumber = 2;
  $pageSize = 2;

  $entity = IblockTable::compileEntity('newsapicode');
  $elementClass = $entity->getDataClass();

  $query = $elementClass::query()
      ->setSelect(['ID', 'NAME'])
      ->setFilter(['=ACTIVE' => 'Y'])
      ->setOrder(['ID' => 'ASC'])
      ->setOffset(($pageNumber - 1) * $pageSize)
      ->setLimit($pageSize);

  $query->countTotal(true);
  $result = $query->exec();

  echo 'Страниц: ', (int)ceil($result->getCount() / $pageSize), PHP_EOL;

  foreach ($result->fetchAll() as $element)
  {
      echo $element['ID'], ' | ', $element['NAME'], PHP_EOL;
  }
  ```

  Например:

  ```text
  Страниц: 2
  3 | Новое веяние в одежде - получено прочное водостойкое соединение
  ```

{% endlist %}

### Прочитать поля связанного элемента

Пример читает торговое предложение и название товара, к которому оно привязано. Работает, если у торгового предложения есть свойство типа «Привязка к элементам» с кодом `CML2_LINK`.

```php
<?php
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$result = CIBlockElement::GetList(
    ['ID' => 'ASC'],
    ['IBLOCK_ID' => 3, 'ACTIVE' => 'Y'],
    false,
    ['nTopCount' => 1],
    ['ID', 'NAME', 'PROPERTY_CML2_LINK.NAME', 'PROPERTY_CML2_LINK.PROPERTY_ARTNUMBER']
);

while ($offer = $result->Fetch())
{
    echo $offer['NAME'], ' → ', $offer['PROPERTY_CML2_LINK_NAME'], PHP_EOL;
    echo '  артикул товара: ', $offer['PROPERTY_CML2_LINK_PROPERTY_ARTNUMBER_VALUE'], PHP_EOL;
}
```

Например:

```text
Штаны Полосатый Рейс → Штаны Полосатый Рейс
  артикул товара: 177-77-хх
```

Связанные элементы на ORM описаны в разделе [Заменить фильтр](../../../modules/iblocks/element-queries.md#classic-filter-replacements).

### Отобрать товары по цене и доступности

Пример читает доступные товары дороже 500 рублей и сортирует их по цене. Поля торгового каталога работают, если установлен модуль `catalog`.

```php
<?php
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');
Loader::includeModule('catalog');

$result = CIBlockElement::GetList(
    ['PRICE_1' => 'ASC'],
    [
        'IBLOCK_ID' => 2,
        'ACTIVE' => 'Y',
        '>PRICE_1' => 500,
        'AVAILABLE' => 'Y',
    ],
    false,
    ['nTopCount' => 3],
    ['ID', 'NAME', 'PRICE_1', 'CURRENCY_1']
);

while ($product = $result->Fetch())
{
    echo $product['NAME'], ' — ', $product['PRICE_1'], ' ', $product['CURRENCY_1'], PHP_EOL;
}
```

Например:

```text
Ремень Грубая Кожа — 715.00000000 RUB
Ремень Элегантность — 730.00000000 RUB
Футболка Женская Чистота — 749.00000000 RUB
```

### Прочитать элемент со всеми свойствами

Пример читает один элемент методом `GetNextElement()` и выводит значения двух свойств. В выборке обязателен `IBLOCK_ID`, иначе `GetProperties()` вернет пустой массив.

```php
<?php
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$result = CIBlockElement::GetList(
    [],
    ['IBLOCK_ID' => 2, 'ID' => 4],
    false,
    false,
    ['ID', 'NAME', 'IBLOCK_ID']
);

$element = $result->GetNextElement();
if (!$element)
{
    throw new RuntimeException('Элемент не найден');
}

$fields = $element->GetFields();
$properties = $element->GetProperties();

echo 'Название: ', $fields['NAME'], PHP_EOL;
echo 'Артикул: ', $properties['ARTNUMBER']['VALUE'], PHP_EOL;
echo 'Материал: ', implode(', ', (array)$properties['MATERIAL']['VALUE']), PHP_EOL;
```

Например:

```text
Название: Штаны Полосатый Рейс
Артикул: 177-77-хх
Материал: трикотаж
```

### Посчитать элементы

Пример считает элементы и проверяет тип результата: с `true` в `$arGroupBy` метод возвращает число строкой.

```php
<?php
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$count = CIBlockElement::GetList([], ['IBLOCK_ID' => 2, 'ACTIVE' => 'Y'], true);

echo 'Тип: ', gettype($count), PHP_EOL;
echo 'Количество: ', (int)$count, PHP_EOL;
```

Например:

```text
Тип: string
Количество: 39
```

### Сгруппировать элементы

Пример группирует элементы по инфоблоку: в строке результата появляется ключ `CNT` с числом элементов группы.

```php
<?php
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$grouped = CIBlockElement::GetList([], ['IBLOCK_ID' => 2], ['IBLOCK_ID']);
$row = $grouped->Fetch();

echo 'Ключи группировки: ', implode(', ', array_keys($row)), PHP_EOL;
echo 'CNT: ', $row['CNT'], PHP_EOL;
```

Например:

```text
Ключи группировки: IBLOCK_ID, CNT
CNT: 39
```

### Объединить условия через ИЛИ

Пример объединяет два условия по свойству через ИЛИ.

```php
<?php
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$result = CIBlockElement::GetList(
    ['ID' => 'ASC'],
    [
        'IBLOCK_ID' => 2,
        [
            'LOGIC' => 'OR',
            '=PROPERTY_ARTNUMBER' => '177-77-хх',
            '=PROPERTY_MATERIAL' => 'трикотаж',
        ],
    ],
    false,
    ['nTopCount' => 5],
    ['ID', 'NAME']
);

while ($element = $result->Fetch())
{
    echo $element['ID'], ' | ', $element['NAME'], PHP_EOL;
}
```

Например:

```text
4 | Штаны Полосатый Рейс
6 | Штаны Цветочная Поляна
8 | Платье Весенняя Легкость
10 | Платье Красная Фея
18 | Футболка Мужская Чистота
```

## Смотрите также

- [Отфильтровать по свойству](../../../modules/iblocks/element-queries.md#filter-by-property)
- [Ограничить выборку](../../../modules/iblocks/element-queries.md#limit)
- [Заменить CIBlockElement::GetList()](../../../modules/iblocks/element-queries.md#classic-getlist-replacements)
- [Получить элемент по идентификатору](get-by-id.md)
