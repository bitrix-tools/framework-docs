---
title: Получить язык сайта по умолчанию SiteTable::getDefaultLanguageId
description: Метод SiteTable::getDefaultLanguageId возвращает код языка активного сайта по умолчанию или null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SiteTable::getDefaultLanguageId` возвращает код языка сайта по умолчанию, например `ru`. Метод получает сайт через [getDefaultSite](get-default-site.md).

Сигнатура метода в классе `Bitrix\Main\SiteTable`:

```php
public static function getDefaultLanguageId(): ?string
```

## Возвращаемое значение

Метод возвращает значение поля `LANGUAGE_ID` сайта по умолчанию. Если сайт по умолчанию не активен или его нет, метод возвращает `null`.

## Особенности

Метод выбирает поля `LID` и `LANGUAGE_ID`, как и [getDefaultSiteId](get-default-site-id.md). Поэтому оба метода используют одну запись кеша ORM.

## Примеры

**Пример.** Код выводит язык сайта по умолчанию:

```php
<?php
use Bitrix\Main\SiteTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo SiteTable::getDefaultLanguageId() ?? 'No default site';
```

Код выведет `ru`.

## Смотрите также

- [SiteTable::getDefaultSite](get-default-site.md)
- [SiteTable::getDefaultSiteId](get-default-site-id.md)
