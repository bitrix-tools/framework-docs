---
title: Проверить доверенный хост UrlPreview::isHostTrusted
description: Метод UrlPreview::isHostTrusted проверяет, входит ли домен адреса в список доверенных видеохостингов и соцсетей.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UrlPreview::isHostTrusted` проверяет, входит ли домен адреса в список доверенных. Для доверенных доменов класс загружает метаданные видео и собирает рамку проигрывателя.

Сигнатура метода в классе `Bitrix\Main\UrlPreview\UrlPreview`:

```php
public static function isHostTrusted(Uri $uri)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| uri\* | `Bitrix\Main\Web\Uri` | Адрес страницы. Метод проверяет только хост |

## Возвращаемое значение

`true`, если домен второго уровня есть в списке доверенных, и `false` в остальных случаях.

## Особенности

Метод берет последние две части хоста, поэтому поддомен доверенного домена тоже проходит проверку. Хост из одной части без точки дает `false`.

Список доверенных доменов задан в защищенном статическом свойстве класса `$trustedHosts`. В него входят домены видеохостингов, например `rutube.ru`.

## Примеры

**Пример.** Код проверяет адрес видео на `rutube.ru` и адрес сайта `bitrix24.ru`, которого нет в списке доверенных:

```php
<?php
use Bitrix\Main\UrlPreview\UrlPreview;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_export(UrlPreview::isHostTrusted(new Uri('https://rutube.ru/video/775092774f88bfa2caba96d3232ba05b/')));
echo PHP_EOL;
var_export(UrlPreview::isHostTrusted(new Uri('https://www.bitrix24.ru/')));
```

Код выведет:

```text
true
false
```

## Смотрите также

- [fetchVideoMetaData](fetch-video-metadata.md)
- [getInnerFrameUrl](get-inner-frame-url.md)
