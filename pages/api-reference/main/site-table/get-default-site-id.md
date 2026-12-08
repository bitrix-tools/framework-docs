---
title: Получить идентификатор сайта по умолчанию SiteTable::getDefaultSiteId
description: Метод SiteTable::getDefaultSiteId возвращает идентификатор активного сайта по умолчанию или null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SiteTable::getDefaultSiteId` возвращает идентификатор сайта по умолчанию, например `s1`. Метод получает сайт через [getDefaultSite](get-default-site.md).

Сигнатура метода в классе `Bitrix\Main\SiteTable`:

```php
public static function getDefaultSiteId(): ?string
```

## Возвращаемое значение

Метод возвращает значение поля `LID` сайта по умолчанию. Если сайт по умолчанию не активен или его нет, метод возвращает `null`.

## Особенности

Метод выбирает поля `LID` и `LANGUAGE_ID`, как и [getDefaultLanguageId](get-default-language-id.md). Поэтому оба метода используют одну запись кеша ORM.

## Примеры

**Пример.** Код выводит идентификатор сайта по умолчанию:

```php
<?php
use Bitrix\Main\SiteTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo SiteTable::getDefaultSiteId() ?? 'No default site';
```

Код выведет `s1`.

## Смотрите также

- [SiteTable::getDefaultSite](get-default-site.md)
- [SiteTable::getDefaultLanguageId](get-default-language-id.md)
