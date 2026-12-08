---
title: Получить сайт по умолчанию SiteTable::getDefaultSite
description: Метод SiteTable::getDefaultSite возвращает объект ORM активного сайта по умолчанию или null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SiteTable::getDefaultSite` возвращает объект ORM сайта по умолчанию — сайта, у которого поле `DEF` равно `Y`. Метод выбирает только активный сайт.

Сигнатура метода в классе `Bitrix\Main\SiteTable`:

```php
public static function getDefaultSite(array $selectFields = ['*']): ?EO_Site
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| selectFields | `array` | Задает поля, которые нужно выбрать, в формате ключа `select` метода [getList](../orm/data/data-manager/get-list.md). По умолчанию — `['*']` |

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\EO_Site` с выбранными полями. Объект возвращает значения полей геттерами по имени поля, например `getLid()`, `getDir()`.

Если сайт по умолчанию не активен или его нет, метод возвращает `null`.

## Особенности

Метод читает сайт с кешем ORM на 86 400 секунд.

## Примеры

**Пример.** Код выводит идентификатор и каталог сайта по умолчанию:

```php
<?php
use Bitrix\Main\SiteTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$site = SiteTable::getDefaultSite(['LID', 'DIR']);

if ($site !== null)
{
    echo $site->getLid() . ' ' . $site->getDir();
}
```

Код выведет `s1 /`.

## Смотрите также

- [SiteTable::getDefaultSiteId](get-default-site-id.md)
- [SiteTable::getDefaultLanguageId](get-default-language-id.md)
- [SiteTable::getByDomain](get-by-domain.md)
