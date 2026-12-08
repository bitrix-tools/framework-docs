---
title: Получить корневой каталог сайта SiteTable::getDocumentRoot
description: Метод SiteTable::getDocumentRoot возвращает абсолютный путь к корневому каталогу веб-сервера для сайта из поля DOC_ROOT или общий корневой каталог.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SiteTable::getDocumentRoot` возвращает абсолютный путь к корневому каталогу веб-сервера для сайта. Если у сайта свой корневой каталог в поле `DOC_ROOT`, метод возвращает его, иначе — общий корневой каталог [Application::getDocumentRoot](../application/get-document-root.md). Устаревший метод классического API `CSite::GetSiteDocRoot` вызывает этот метод.

Сигнатура метода в классе `Bitrix\Main\SiteTable`:

```php
public static function getDocumentRoot($siteId = null)
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| siteId | `string` или `null` | Задает идентификатор сайта, например `s1`. По умолчанию — `null`, тогда метод берет сайт текущего контекста |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает строку с абсолютным путем.

Если поле `DOC_ROOT` сайта не пустое, метод возвращает его значение. Метод присоединяет относительный путь из поля к общему корневому каталогу через [Path::combine](../io/path/combine.md).

Если поле `DOC_ROOT` пустое или сайта с таким идентификатором нет, метод возвращает общий корневой каталог `Application::getDocumentRoot()`.

## Особенности

- Метод запоминает путь для каждого сайта до конца запроса и читает запись сайта с кешем ORM на 86 400 секунд.
- Вызов [cleanCache](../orm/data/data-manager/clean-cache.md) у `SiteTable` очищает запомненные пути.

## Примеры

**Пример.** Код выводит корневой каталог сайта `s1`:

```php
<?php
use Bitrix\Main\SiteTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo SiteTable::getDocumentRoot('s1');
```

Код выведет путь, например `/opt/www`.

## Смотрите также

- [Application::getDocumentRoot](../application/get-document-root.md)
- [Path::convertSiteRelativeToAbsolute](../io/path/convert-site-relative-to-absolute.md)
