---
title: Задать ссылку на просмотр элемента ResultItem::setShowLink
description: Метод ResultItem::setShowLink задает ссылку на просмотр элемента и записывает ее в список ссылок под именем show.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ResultItem::setShowLink` задает ссылку на просмотр элемента. Метод записывает ссылку в список ссылок под именем `show` и заменяет прежнюю ссылку с этим именем. В JSON ссылка попадает в ключ `links`.

Сигнатура метода в классе `Bitrix\Main\Search\ResultItem`:

```php
public function setShowLink($showLink)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| showLink\* | `Bitrix\Main\Web\Uri` или `string` | Задает ссылку на просмотр. Строку метод преобразует в объект [Uri](../../web/uri/index.md) |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает тот же объект `ResultItem`, чтобы продолжить цепочку вызовов.

## Примеры

**Пример.** Код заменяет ссылку на просмотр и выводит список ссылок:

```php
<?php
use Bitrix\Main\Search\ResultItem;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$item = new ResultItem('Kilogram', '/units/kg/');
$item->setShowLink(new Uri('/units/view/?code=kg'));

echo json_encode($item->getLinks(), JSON_UNESCAPED_SLASHES);
```

Код выведет `{"show":"/units/view/?code=kg"}`.

## Смотрите также

- [ResultItem::getShowLink](get-show-link.md)
- [ResultItem::addLink](add-link.md)
