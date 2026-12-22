---
title: Задать срок жизни метаданных HtmlDocument::setDateExpire
description: Метод HtmlDocument::setDateExpire задает срок жизни метаданных и оставляет более раннюю дату, если срок уже задан.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HtmlDocument::setDateExpire` задает дату, до которой метаданные считаются свежими. Если срок уже задан, метод оставляет более раннюю дату.

Сигнатура метода в классе `Bitrix\Main\UrlPreview\HtmlDocument`:

```php
public function setDateExpire(DateTime $dateExpire)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| dateExpire\* | `Bitrix\Main\Type\DateTime` | Дата, до которой метаданные остаются свежими |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Метод сравнивает метки времени и записывает дату, только если она раньше сохраненной. Несколько парсеров могут задать свой срок, и документ сохранит самый ранний из них.

Дата принимается только объектом `Bitrix\Main\Type\DateTime`. Строка или объект `DateTimeImmutable` вызовут ошибку типа, потому что параметр объявлен с классом.

## Примеры

**Пример.** Код задает две даты в обратном порядке и читает сохраненную:

```php
<?php
use Bitrix\Main\Type\DateTime;
use Bitrix\Main\UrlPreview\HtmlDocument;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new HtmlDocument('<html></html>', new Uri('https://example.ru/news/demo.html'));

$document->setDateExpire(new DateTime('2026-12-25 00:00:00', 'Y-m-d H:i:s'));
$document->setDateExpire(new DateTime('2026-12-28 00:00:00', 'Y-m-d H:i:s'));

echo $document->getDateExpire()->format('Y-m-d') . PHP_EOL;
```

Код выведет `2026-12-25`: более поздняя дата не заменила сохраненную.

## Смотрите также

- [getDateExpire](get-date-expire.md)
