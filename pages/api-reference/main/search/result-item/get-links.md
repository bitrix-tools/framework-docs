---
title: Получить ссылки элемента ResultItem::getLinks
description: Метод ResultItem::getLinks возвращает именованные ссылки элемента результата поиска, включая ссылку на просмотр show.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ResultItem::getLinks` возвращает ссылки элемента. Ссылку на просмотр конструктор и метод [setShowLink](set-show-link.md) записывают в список под именем `show`. Остальные ссылки добавляют методами [addLink](add-link.md) и [setLinks](set-links.md).

Сигнатура метода в классе `Bitrix\Main\Search\ResultItem`:

```php
public function getLinks()
```

## Возвращаемое значение

Метод возвращает ассоциативный массив. Ключи — имена ссылок, значения — объекты [Uri](../../web/uri/index.md). В JSON объекты `Uri` превращаются в строки.

## Примеры

**Пример.** Код добавляет ссылку на скачивание и выводит имя и адрес каждой ссылки:

```php
<?php
use Bitrix\Main\Search\ResultItem;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$item = (new ResultItem('Report.pdf', '/files/report.pdf'))
    ->addLink('download', '/files/report.pdf?download=y')
;

foreach ($item->getLinks() as $name => $link)
{
    echo $name . ' ' . $link->getUri() . PHP_EOL;
}
```

Код выведет:

```text
show /files/report.pdf
download /files/report.pdf?download=y
```

## Смотрите также

- [ResultItem::addLink](add-link.md)
- [ResultItem::setLinks](set-links.md)
- [ResultItem::getShowLink](get-show-link.md)
