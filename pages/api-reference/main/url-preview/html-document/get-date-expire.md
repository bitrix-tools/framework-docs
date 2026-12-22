---
title: Получить срок жизни метаданных HtmlDocument::getDateExpire
description: Метод HtmlDocument::getDateExpire возвращает дату, до которой метаданные свежие, или null, если срок не задан.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HtmlDocument::getDateExpire` возвращает срок жизни метаданных. Значение задает [setDateExpire](set-date-expire.md). То же значение лежит в поле `DATE_EXPIRE` массива [getMetadata](get-metadata.md).

Сигнатура метода в классе `Bitrix\Main\UrlPreview\HtmlDocument`:

```php
public function getDateExpire(): ?DateTime
```

## Возвращаемое значение

Объект `Bitrix\Main\Type\DateTime` с датой окончания срока или `null`, если срок не задан.

## Примеры

**Пример.** Код задает срок жизни и выводит его:

```php
<?php
use Bitrix\Main\Type\DateTime;
use Bitrix\Main\UrlPreview\HtmlDocument;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new HtmlDocument('<html></html>', new Uri('https://example.ru/news/demo.html'));
var_export($document->getDateExpire());
echo PHP_EOL;

$document->setDateExpire(new DateTime('2026-12-25 00:00:00', 'Y-m-d H:i:s'));
echo $document->getDateExpire()->format('Y-m-d') . PHP_EOL;
```

Код выведет:

```text
NULL
2026-12-25
```

## Смотрите также

- [setDateExpire](set-date-expire.md)
- [getMetadata](get-metadata.md)
