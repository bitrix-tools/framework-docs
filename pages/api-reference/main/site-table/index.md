---
title: SiteTable — ORM-класс сайтов
description: Класс Bitrix\Main\SiteTable читает записи сайтов через ORM, находит сайт по домену и каталогу, возвращает сайт по умолчанию и корневой каталог сайта.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `SiteTable` — ORM-класс сайтов. Методы `getList`, `getById`, `getRow`, `query` и другие методы выборки [DataManager](../orm/data/data-manager/index.md) читают записи сайтов — идентификатор, каталог, язык, региональные настройки.

Собственные методы класса находят сайт по домену и каталогу, возвращают сайт по умолчанию, его идентификатор и язык, а также корневой каталог веб-сервера для сайта.

Чтобы создать или изменить сайт, используйте класс `CSite` из классического API. Он сохраняет домены и шаблоны сайта и проверяет поля. Подробнее — в статье [Сайты](../../../cms-basics/sites.md).

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [getDocumentRoot](get-document-root.md) | Возвращает абсолютный путь к корневому каталогу веб-сервера для сайта | |
| [getByDomain](get-by-domain.md) | Находит активный сайт по домену и каталогу запроса | |
| [getDefaultSite](get-default-site.md) | Возвращает объект активного сайта по умолчанию | |
| [getDefaultLanguageId](get-default-language-id.md) | Возвращает язык сайта по умолчанию | |
| [getDefaultSiteId](get-default-site-id.md) | Возвращает идентификатор сайта по умолчанию | |

## Поля

### Основные поля

| Поле | Тип | Описание |
| --- | --- | --- |
| `LID` | `StringField` | Идентификатор сайта, например `s1`, первичный ключ |
| `SORT` | `IntegerField` | Сортировка сайта |
| `DEF` | `BooleanField` | Признак сайта по умолчанию, значения `N` и `Y` |
| `ACTIVE` | `BooleanField` | Активность сайта, значения `N` и `Y` |
| `NAME` | `StringField` | Название сайта в административном разделе |
| `DIR` | `StringField` | Каталог сайта от корня, например `/`. В административном разделе — поле «Папка сайта» |
| `LANGUAGE_ID` | `StringField` | Код языка сайта, например `ru` |
| `DOC_ROOT` | `StringField` | Корневой каталог веб-сервера для сайта. Пустое значение — общий корневой каталог |
| `DOMAIN_LIMITED` | `BooleanField` | Признак того, что у сайта есть список доменов, значения `N` и `Y` |
| `SERVER_NAME` | `StringField` | Адрес сервера сайта без протокола |
| `SITE_NAME` | `StringField` | Название сайта для посетителей |
| `EMAIL` | `StringField` | Адрес отправителя писем сайта по умолчанию |
| `CULTURE_ID` | `IntegerField` | Идентификатор региональных настроек сайта |

### Вычисляемые поля

| Поле | Описание |
| --- | --- |
| `ID` | Повторяет значение `LID` |
| `DIR_LENGTH` | Длина значения `DIR` |
| `DOC_ROOT_LENGTH` | Длина значения `DOC_ROOT`, `0` для пустого значения |

Выборка по маске `*` не возвращает вычисляемые поля. Перечислите их в ключе `select`.

### Связи

| Поле | Связанный ORM-класс | Описание |
| --- | --- | --- |
| `LANGUAGE` | [Bitrix\Main\Localization\LanguageTable](../localization/language-table/index.md) | Язык с кодом из `LANGUAGE_ID`, соединение `INNER JOIN` |
| `CULTURE` | [Bitrix\Main\Localization\CultureTable](../localization/culture-table/index.md) | Региональные настройки с идентификатором из `CULTURE_ID`, соединение `INNER JOIN` |

ORM-класс [Bitrix\Main\SiteDomainTable](../site-domain-table/index.md) хранит домены сайта. У `SiteTable` нет связи с ним.

**Пример.** Код выводит идентификатор, каталог, язык и формат даты сайта `s1`:

```php
<?php
use Bitrix\Main\SiteTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$site = SiteTable::getList([
    'select' => ['LID', 'DIR', 'LANGUAGE_ID', 'FORMAT_DATE' => 'CULTURE.FORMAT_DATE'],
    'filter' => ['=LID' => 's1'],
])->fetch();

echo $site['LID'] . ' ' . $site['DIR'] . ' ' . $site['LANGUAGE_ID'] . ' ' . $site['FORMAT_DATE'];
```

Код выведет `s1 / ru DD.MM.YYYY`.

## Наследование

Класс наследует [Bitrix\Main\ORM\Data\DataManager](../orm/data/data-manager/index.md).

### Реализация методов базового класса

| Метод | Особенность реализации |
| --- | --- |
| [cleanCache](../orm/data/data-manager/clean-cache.md) | Кроме кеша выборок, очищает запомненные корневые каталоги сайтов, которые возвращает [getDocumentRoot](get-document-root.md) |

### Унаследованные методы

Методы выборки `getList`, `getById`, `getByPrimary`, `getRow`, `getCount`, `query` и методы работы с объектами `createObject`, `wakeUpObject` работают как в классе [DataManager](../orm/data/data-manager/index.md).

## Смотрите также

- [Сайты](../../../cms-basics/sites.md)
- [Context::getSite](../context/get-site.md)
- [Context::getSiteObject](../context/get-site-object.md)
