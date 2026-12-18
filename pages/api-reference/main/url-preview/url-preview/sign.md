---
title: Подписать значение UrlPreview::sign
description: Метод UrlPreview::sign подписывает значение солью url_preview через подписчик главного модуля.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UrlPreview::sign` подписывает значение солью `SIGN_SALT`. Подпись используют, когда идентификатор метаданных передают в адресе и нужно убедиться, что его не подменили.

Сигнатура метода в классе `Bitrix\Main\UrlPreview\UrlPreview`:

```php
public static function sign($id)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| id\* | `mixed` | Значение для подписи. Метод приводит его к строке |

## Возвращаемое значение

Строка вида `значение.подпись`, где после точки стоит подпись `Signer` с солью `url_preview`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\ArgumentTypeException` | Подписчик не смог обработать значение переданного типа |

## Особенности

Подпись зависит от ключа установки, поэтому на другой установке то же значение получит другую подпись.

Проверять подпись нужно тем же ключом и той же солью через `Signer::unsign`.

## Примеры

**Пример.** Код подписывает идентификатор `42`:

```php
<?php
use Bitrix\Main\UrlPreview\UrlPreview;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo UrlPreview::sign('42');
```

Код выведет:

```text
42.7509f1b9301e8e5984eba8d822c2d1cf8097700d26503bbefca4976521cae4f3
```

## Смотрите также

- [getInnerFrameUrl](get-inner-frame-url.md)
- [UrlMetadataTable](../url-metadata-table/index.md)
