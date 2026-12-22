---
title: SiteDomainTable — ORM-класс доменов сайтов
description: Класс Bitrix\Main\SiteDomainTable читает через ORM доменные имена сайтов, по которым ядро определяет текущий сайт.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `SiteDomainTable` — ORM-класс доменов сайтов. Одна запись — одно доменное имя одного сайта. В настройках сайта поле «Доменное имя» задает домены. Если у сайта нет доменов, сайт подходит для любого домена. Подробнее — в статье [Многосайтовость](../../../advanced/multisite.md).

Методы `getList`, `query` и другие методы выборки [DataManager](../orm/data/data-manager/index.md) читают домены. Например, метод [SiteTable::getByDomain](../site-table/get-by-domain.md) находит по доменам сайт текущего запроса. Метод сортирует домены по длине, чтобы сначала проверить самые длинные.

Чтобы изменить домены сайта, передайте ключ `DOMAINS` в метод `CSite::Add` или `CSite::Update` классического API. Метод `CSite::Update` заменяет весь список доменов сайта. Перед записью он приводит домены к нижнему регистру, убирает протокол и завершающий слеш, переводит кириллические домены в Punycode. Затем метод обновляет у сайта признак `DOMAIN_LIMITED`. Методы записи `SiteDomainTable` ничего из этого не делают. Метод `CSite::Delete` удаляет домены вместе с сайтом.

## Поля {#fields}

### Основные поля

| Поле | Тип | Обязательное | Описание |
| --- | --- | --- | --- |
| `LID` | `StringField` | нет | Идентификатор сайта, например `s1`. Часть первичного ключа |
| `DOMAIN` | `StringField` | нет | Доменное имя без протокола, например `example.ru`. Часть первичного ключа |

Первичный ключ составной — из полей `LID` и `DOMAIN`. ORM не отмечает поля класса обязательными и не проверяет их заполнение.

### Вычисляемые поля

| Поле | Описание |
| --- | --- |
| `DOMAIN_LENGTH` | Длина значения `DOMAIN`. Класс [ExpressionField](../orm/fields/expression-field/index.md) строит это поле через функцию длины строки базы данных |

Выборка по маске `*` не возвращает вычисляемое поле. Перечислите его в ключе `select`.

### Связи

| Поле | Связанный ORM-класс | Описание |
| --- | --- | --- |
| `SITE` | [Bitrix\Main\SiteTable](../site-table/index.md) | Сайт с идентификатором из `LID`, соединение `LEFT JOIN` |

В карте полей связь `SITE` ссылается на класс `Bitrix\Main\Site`. ORM сама дописывает к имени суффикс `Table`, и связь ведет к классу `SiteTable`. У класса `SiteTable` нет обратной связи с доменами.

**Пример.** Код добавляет домен `demo-api.example.ru` сайту по умолчанию и читает длину домена из вычисляемого поля. Код пишет домен методом `add`, чтобы не менять список доменов сайта. Метод `CSite::Update` заменил бы этот список целиком. Блок `finally` удаляет домен:

```php
<?php
use Bitrix\Main\SiteDomainTable;
use Bitrix\Main\SiteTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$primary = [
    'LID' => SiteTable::getDefaultSiteId(),
    'DOMAIN' => 'demo-api.example.ru',
];

try
{
    SiteDomainTable::add($primary);

    $domain = SiteDomainTable::getRow([
        'select' => ['DOMAIN', 'DOMAIN_LENGTH'],
        'filter' => [
            '=LID' => $primary['LID'],
            '=DOMAIN' => $primary['DOMAIN'],
        ],
    ]);

    echo $domain['DOMAIN'] . ' ' . $domain['DOMAIN_LENGTH'];
}
finally
{
    SiteDomainTable::delete($primary);
}
```

Код выведет `demo-api.example.ru 19`.

## Методы трейтов {#trait-methods}

| Метод | Трейт | Описание |
| --- | --- | --- |
| [deleteByFilter](../orm/data/internal/delete-by-filter-trait/delete-by-filter.md) | [DeleteByFilterTrait](../orm/data/internal/delete-by-filter-trait/index.md) | Удаляет домены, которые подходят под фильтр, одним запросом |

## Наследование {#inheritance}

Класс наследует [Bitrix\Main\ORM\Data\DataManager](../orm/data/data-manager/index.md). Кроме описания таблицы в `getTableName` и `getMap`, класс не объявляет своих методов.

### Унаследованные методы {#inherited-methods}

Методы выборки `getList`, `getByPrimary`, `getRow`, `getCount`, `query` и методы записи `add`, `update`, `delete` работают как в классе [DataManager](../orm/data/data-manager/index.md).

## Смотрите также

- [SiteTable](../site-table/index.md)
- [SiteTable::getByDomain](../site-table/get-by-domain.md)
- [Сайты](../../../cms-basics/sites.md)
- [Многосайтовость](../../../advanced/multisite.md)
