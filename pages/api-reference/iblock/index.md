---
title: Модуль Информационные блоки iblock
description: 'Справочник API модуля Информационные блоки: ORM-классы и методы классического API для работы с элементами, разделами, свойствами, инфоблоками и их типами.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Модуль Информационные блоки хранит структурированные данные: новости, товары, статьи. У модуля два API — D7 с ORM и классический API. Какой из них подходит для задачи, описано в статье [Как выбрать API инфоблоков](../../modules/iblocks/api.md).

## Выбрать по задаче {#tasks}

Если в колонке D7 указан способ, в новом коде начните с него. Прочерк означает, что D7-способа нет или он выполняет только часть работы. В этом случае используйте классический API.

### Элементы {#tasks-elements}

| Задача | D7 | Классический API |
| --- | --- | --- |
| Получить список элементов | [`Element{ApiCode}Table::query()`](../../modules/iblocks/element-queries.md#build-query) | [CIBlockElement::GetList](ciblock-element/get-list.md), если нужна проверка прав |
| Создать, изменить или удалить элемент | — | [CIBlockElement::Add](ciblock-element/add.md), [CIBlockElement::Update](ciblock-element/update.md), [CIBlockElement::Delete](ciblock-element/delete.md) |
| Прочитать значения свойств элемента | [`Element{ApiCode}Table`](../../modules/iblocks/property-values.md#read-values) с кодами свойств в выборке | [CIBlockElement::GetProperty](ciblock-element/get-property.md) в коде на классическом API |
| Изменить значения свойств элемента | [`set()` и `save()`](../../modules/iblocks/property-values.md#write-values) объекта элемента | [CIBlockElement::SetPropertyValuesEx](ciblock-element/set-property-values-ex.md), если проект обрабатывает события этого метода |
| Получить разделы элемента | [`SectionElementTable::getList()`](section-element-table/index.md) | [CIBlockElement::GetElementGroups](ciblock-element/get-element-groups.md) в коде на классическом API |
| Привязать элемент к разделам | — | [CIBlockElement::SetElementSection](ciblock-element/set-element-section.md) |
| Создать символьный код элемента | — | [CIBlockElement::createMnemonicCode](ciblock-element/create-mnemonic-code.md) |
| Обновить элемент в поисковом индексе | — | [CIBlockElement::UpdateSearch](ciblock-element/update-search.md) |

### Разделы {#tasks-sections}

| Задача | D7 | Классический API |
| --- | --- | --- |
| Получить список разделов | [`Section{ID}Table::query()`](../../modules/iblocks/sections.md#get-sections) | [CIBlockSection::GetList](ciblock-section/get-list.md), если нужна проверка прав |
| Получить дерево разделов | [`Section{ID}Table`](../../modules/iblocks/sections.md#get-tree) с сортировкой по `LEFT_MARGIN` | [CIBlockSection::GetTreeList](ciblock-section/get-tree-list.md), если нужна проверка прав |
| Получить путь к разделу | [`Section{ID}Table`](../../modules/iblocks/sections.md#get-path) с условием по границам дерева | [CIBlockSection::GetNavChain](ciblock-section/get-nav-chain.md) в коде на классическом API |
| Создать, изменить или удалить раздел | — | [CIBlockSection::Add](ciblock-section/add.md), [CIBlockSection::Update](ciblock-section/update.md), [CIBlockSection::Delete](ciblock-section/delete.md) |
| Создать символьный код раздела | — | [CIBlockSection::createMnemonicCode](ciblock-section/create-mnemonic-code.md) |

### Инфоблоки {#tasks-iblocks}

| Задача | D7 | Классический API |
| --- | --- | --- |
| Получить список инфоблоков | [`IblockTable::getList()`](iblock-table/index.md) | [CIBlock::GetList](ciblock/get-list.md), если нужна проверка прав |
| Получить инфоблок по идентификатору | [`IblockTable::getByPrimary()`](iblock-table/index.md) | [CIBlock::GetByID](ciblock/get-by-id.md), если нужна проверка прав |
| Найти инфоблок по символьному коду | [IblockTable::resolveIdByCode](iblock-table/resolve-id-by-code.md) | [CIBlock::GetList](ciblock/get-list.md), если нужна проверка прав |
| Получить ORM-класс элементов по `ID` инфоблока | [Iblock::getEntityDataClass](iblock/get-entity-data-class.md) | — |
| Найти инфоблоки по настройкам полей | [`IblockFieldTable::getList()`](iblock-field-table/index.md) | — |
| Получить сайты инфоблока | [`IblockSiteTable::getList()`](iblock-site-table/index.md) | `CIBlock::GetSite()` в коде на классическом API |
| Прочитать настройки инфоблока и его полей | — | [CIBlock::GetArrayByID](ciblock/get-array-by-id.md), [CIBlock::GetFields](ciblock/get-fields.md) |
| Создать, изменить или удалить инфоблок | — | [CIBlock::Add](ciblock/add.md), [CIBlock::Update](ciblock/update.md), [CIBlock::Delete](ciblock/delete.md) |
| Настроить и проверить простые права | — | [CIBlock::SetPermission](ciblock/set-permission.md), [CIBlock::GetPermission](ciblock/get-permission.md) |
| Построить адрес элемента или раздела | — | [CIBlock::ReplaceDetailUrl](ciblock/replace-detail-url.md), [CIBlock::ReplaceSectionUrl](ciblock/replace-section-url.md) |
| Связать кеш с инфоблоком и сбросить его | — | [CIBlock::registerWithTagCache](ciblock/register-with-tag-cache.md), [CIBlock::clearIblockTagCache](ciblock/clear-iblock-tag-cache.md) |

### Свойства {#tasks-properties}

| Задача | D7 | Классический API |
| --- | --- | --- |
| Получить свойства инфоблока | [`PropertyTable::getList()`](property-table/index.md) | [CIBlockProperty::GetList](ciblock-property/get-list.md) в коде на классическом API |
| Создать, изменить или удалить свойство | — | [CIBlockProperty::Add](ciblock-property/add.md), [CIBlockProperty::Update](ciblock-property/update.md), [CIBlockProperty::Delete](ciblock-property/delete.md) |
| Получить варианты свойства-списка | [`PropertyEnumerationTable::getList()`](property-enumeration-table/index.md) | [CIBlockPropertyEnum::GetList](ciblock-property-enum/get-list.md) в коде на классическом API |
| Добавить, изменить или удалить один вариант списка | — | [CIBlockPropertyEnum::Add](ciblock-property-enum/add.md), [CIBlockPropertyEnum::Update](ciblock-property-enum/update.md), [CIBlockPropertyEnum::Delete](ciblock-property-enum/delete.md) |
| Заменить весь набор вариантов списка | — | [CIBlockProperty::UpdateEnum](ciblock-property/update-enum.md) |

### Типы инфоблоков {#tasks-types}

| Задача | D7 | Классический API |
| --- | --- | --- |
| Получить список типов | [`TypeTable::getList()`](type-table/index.md) | [CIBlockType::GetList](ciblock-type/get-list.md) в коде на классическом API |
| Создать тип | [`TypeTable::add()`](type-table/index.md#create) и [`TypeLanguageTable::add()`](type-language-table/index.md) | [CIBlockType::Add](ciblock-type/add.md) в коде на классическом API |
| Удалить тип вместе с инфоблоками | — | [CIBlockType::Delete](ciblock-type/delete.md) |

## Классы D7 {#d7}

ORM-классы читают данные всех инфоблоков без проверки прав пользователя. Для записи используйте классический API. Исключение — типы инфоблоков и их названия: их создают через `TypeTable` и `TypeLanguageTable`.

| Класс | Пространство имен | Назначение |
| --- | --- | --- |
| [IblockTable](iblock-table/index.md) | `Bitrix\Iblock` | Читает инфоблоки и их настройки, создает ORM-класс элементов по символьному коду API, находит инфоблок по символьному коду |
| [Iblock](iblock/index.md) | `Bitrix\Iblock` | Объект ORM инфоблока: дает ORM-класс элементов по `ID` инфоблока и читает поля инфоблока |
| [IblockFieldTable](iblock-field-table/index.md) | `Bitrix\Iblock` | Читает настройки полей элемента и раздела у многих инфоблоков: обязательность и значение по умолчанию |
| [SectionTable](section-table/index.md) | `Bitrix\Iblock` | Читает разделы: название, активность, положение в дереве, связи с инфоблоком и родителем |
| [ElementTable](element-table/index.md) | `Bitrix\Iblock` | Читает базовые поля элементов без свойств, связи с инфоблоком и основным разделом |
| [PropertyTable](property-table/index.md) | `Bitrix\Iblock` | Читает описания свойств: тип, множественность, настройки пользовательского типа |
| [PropertyEnumerationTable](property-enumeration-table/index.md) | `Bitrix\Iblock` | Читает варианты свойств-списков: текст, внешний код, сортировку и признак значения по умолчанию |
| [SectionElementTable](section-element-table/index.md) | `Bitrix\Iblock` | Читает привязки элементов к разделам: разделы элемента, элементы раздела и их число |
| [IblockSiteTable](iblock-site-table/index.md) | `Bitrix\Iblock` | Читает привязки инфоблоков к сайтам: сайты инфоблока и инфоблоки сайта |
| [TypeTable](type-table/index.md) | `Bitrix\Iblock` | Читает и создает типы инфоблоков, сбрасывает кеш типов |
| [TypeLanguageTable](type-language-table/index.md) | `Bitrix\Iblock` | Читает и записывает названия типов инфоблоков, их разделов и элементов на языках |

## Классический API {#classic}

| Класс | Назначение |
| --- | --- |
| [CIBlockElement](ciblock-element/index.md) | Читает и изменяет элементы инфоблоков: поля, значения свойств, привязку к разделам и символьный код |
| [CIBlockSection](ciblock-section/index.md) | Читает и изменяет разделы инфоблоков, строит дерево и цепочку разделов, считает элементы |
| [CIBlock](ciblock/index.md) | Читает и изменяет инфоблоки классического API: настройки, права, адреса страниц и тегированный кеш |
| [CIBlockProperty](ciblock-property/index.md) | Читает и изменяет свойства инфоблоков, заменяет варианты списка, возвращает описание пользовательских типов |
| [CIBlockPropertyEnum](ciblock-property-enum/index.md) | Читает и изменяет отдельные варианты свойств-списков |
| [CIBlockType](ciblock-type/index.md) | Читает и изменяет типы инфоблоков и их названия на разных языках |
