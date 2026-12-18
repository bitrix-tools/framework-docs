---
title: Добавить ссылку элемента ResultItem::addLink
description: Метод ResultItem::addLink добавляет ссылку элемента результата поиска под именем или заменяет ссылку с тем же именем.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ResultItem::addLink` добавляет ссылку под именем, например ссылку на скачивание файла. Если ссылка с таким именем уже есть, метод заменяет ее. Остальные ссылки метод не меняет.

Сигнатура метода в классе `Bitrix\Main\Search\ResultItem`:

```php
public function addLink($name, $link)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Задает имя ссылки, например `download` |
| link\* | `Bitrix\Main\Web\Uri` или `string` | Задает адрес ссылки. Строку метод преобразует в объект [Uri](../../web/uri/index.md) |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает тот же объект `ResultItem`, чтобы продолжить цепочку вызовов.

## Особенности

Вызов с именем `show` заменяет ссылку на просмотр в списке ссылок, но не меняет значение, которое возвращает [getShowLink](get-show-link.md). Чтобы заменить ссылку на просмотр целиком, используйте метод [setShowLink](set-show-link.md).

## Примеры

**Пример.** Код добавляет ссылку на скачивание и выводит список ссылок:

```php
<?php
use Bitrix\Main\Search\ResultItem;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$item = (new ResultItem('Report.pdf', '/files/report.pdf'))
    ->addLink('download', '/files/report.pdf?download=y')
;

echo json_encode($item->getLinks(), JSON_UNESCAPED_SLASHES);
```

Код выведет `{"show":"/files/report.pdf","download":"/files/report.pdf?download=y"}`.

## Смотрите также

- [ResultItem::setLinks](set-links.md)
- [ResultItem::getLinks](get-links.md)
