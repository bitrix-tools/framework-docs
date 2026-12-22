---
title: SiteTemplateTable — ORM-класс шаблонов сайтов и условий их применения
description: Класс Bitrix\Main\SiteTemplateTable читает через ORM привязки шаблонов к сайтам — шаблон, условие применения и сортировку.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `SiteTemplateTable` — ORM-класс привязок шаблонов к сайтам. Одна запись — один шаблон сайта с условием применения и сортировкой. В настройках сайта раздел «Шаблон сайта» задает эти записи. Подробнее — в разделе [Условия применения шаблона](../../../cms-basics/site-templates.md#template-conditions) статьи о шаблонах сайтов.

Методы `getList`, `query` и другие методы выборки [DataManager](../orm/data/data-manager/index.md) читают привязки, например шаблоны одного сайта. Метод `CSite::GetTemplateList` классического API возвращает результат такой выборки для сайта, отсортированный по полю `SORT`.

Метод `CSite::GetCurTemplate` выбирает шаблон текущей страницы:

1. Читает привязки текущего сайта. Сначала идут записи с условием, затем без условия, внутри каждой группы — по возрастанию `SORT`. Для такого порядка метод сортирует по вычисляемому полю `EMPTY_CONDITION`.
2. Выполняет условие из поля `CONDITION` как выражение PHP и пропускает запись, если условие ложно.
3. Берет первый шаблон, каталог которого существует. Если такого шаблона нет, берет шаблон `.default`.
4. Отправляет событие `OnGetCurrentSiteTemplate`. Обработчик события может заменить шаблон.

Чтобы изменить шаблоны сайта, передайте ключ `TEMPLATE` в метод `CSite::Add` или `CSite::Update`. Метод `CSite::Update` заменяет все привязки сайта и пропускает строки с пустым именем шаблона. Метод `CSite::Delete` удаляет привязки вместе с сайтом.

{% note warning "" %}

Ядро выполняет значение поля `CONDITION` как код PHP. Не записывайте в поле данные из запроса или от пользователя. В административном разделе только пользователь с правом `edit_php` может сохранить условие «Выражение PHP». Методы записи `SiteTemplateTable` не проверяют права.

{% endnote %}

## Поля {#fields}

### Основные поля

| Поле | Тип | Обязательное | Описание |
| --- | --- | --- | --- |
| `ID` | `IntegerField` | нет | Идентификатор привязки, первичный ключ. База данных заполняет его сама |
| `SITE_ID` | `StringField` | нет | Идентификатор сайта, например `s1` |
| `CONDITION` | `StringField` | нет | Условие применения — выражение PHP, например `CSite::InDir('/news/')`. Пустое значение — шаблон без условия |
| `SORT` | `IntegerField` | нет | Сортировка. Чем меньше число, тем раньше метод `CSite::GetCurTemplate` проверяет запись |
| `TEMPLATE` | `StringField` | нет | Имя каталога шаблона, например `.default` |

ORM не отмечает поля класса обязательными и не проверяет их заполнение.

### Вычисляемые поля

| Поле | Описание |
| --- | --- |
| `EMPTY_CONDITION` | `1`, если поле `CONDITION` пустое или равно `NULL`, иначе `2` |

Выборка по маске `*` не возвращает вычисляемое поле. Перечислите его в ключе `select`.

### Связи

| Поле | Связанный ORM-класс | Описание |
| --- | --- | --- |
| `SITE` | [Bitrix\Main\SiteTable](../site-table/index.md) | Сайт с идентификатором из `SITE_ID`, соединение `LEFT JOIN` |

В карте полей связь `SITE` ссылается на класс `Bitrix\Main\Site`. ORM сама дописывает к имени суффикс `Table`, и связь ведет к классу `SiteTable`.

**Пример.** Код добавляет сайту по умолчанию привязку шаблона `demo_api_template` с условием для каталога `/demo_api/` и читает ее вместе с вычисляемым полем `EMPTY_CONDITION`. Каталога такого шаблона нет, поэтому метод `CSite::GetCurTemplate` пропустит привязку. Блок `finally` удаляет привязку:

```php
<?php
use Bitrix\Main\SiteTable;
use Bitrix\Main\SiteTemplateTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$id = 0;

try
{
    $id = SiteTemplateTable::add([
        'SITE_ID' => SiteTable::getDefaultSiteId(),
        'CONDITION' => "CSite::InDir('/demo_api/')",
        'SORT' => 1000,
        'TEMPLATE' => 'demo_api_template',
    ])->getId();

    $template = SiteTemplateTable::getRow([
        'select' => ['TEMPLATE', 'EMPTY_CONDITION'],
        'filter' => ['=ID' => $id],
    ]);

    echo $template['TEMPLATE'] . ' ' . $template['EMPTY_CONDITION'];
}
finally
{
    if ($id > 0)
    {
        SiteTemplateTable::delete($id);
    }
}
```

Код выведет `demo_api_template 2`.

## Методы трейтов {#trait-methods}

| Метод | Трейт | Описание |
| --- | --- | --- |
| [deleteByFilter](../orm/data/internal/delete-by-filter-trait/delete-by-filter.md) | [DeleteByFilterTrait](../orm/data/internal/delete-by-filter-trait/index.md) | Удаляет привязки, которые подходят под фильтр, одним запросом |

## Наследование {#inheritance}

Класс наследует [Bitrix\Main\ORM\Data\DataManager](../orm/data/data-manager/index.md). Кроме описания таблицы в `getTableName` и `getMap`, класс не объявляет своих методов.

### Унаследованные методы {#inherited-methods}

Методы выборки `getList`, `getById`, `getByPrimary`, `getRow`, `getCount`, `query` и методы записи `add`, `update`, `delete` работают как в классе [DataManager](../orm/data/data-manager/index.md).

## Смотрите также

- [Шаблоны сайтов](../../../cms-basics/site-templates.md)
- [SiteTable](../site-table/index.md)
- [Сайты](../../../cms-basics/sites.md)
