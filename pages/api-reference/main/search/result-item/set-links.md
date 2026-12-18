---
title: Заменить ссылки элемента ResultItem::setLinks
description: Метод ResultItem::setLinks заменяет все ссылки элемента результата поиска, включая ссылку на просмотр show.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ResultItem::setLinks` заменяет весь список ссылок элемента. Метод удаляет и ссылку на просмотр `show`, если ее нет в новом списке. Чтобы добавить одну ссылку и сохранить остальные, используйте метод [addLink](add-link.md).

Сигнатура метода в классе `Bitrix\Main\Search\ResultItem`:

```php
public function setLinks(array $links)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| links\* | `array` | Задает ссылки. Ключи — имена ссылок, значения — объекты `Bitrix\Main\Web\Uri` или строки. Строки метод преобразует в объекты [Uri](../../web/uri/index.md) |

## Возвращаемое значение

Метод возвращает тот же объект `ResultItem`, чтобы продолжить цепочку вызовов.

## Особенности

Метод не меняет значение, которое возвращает [getShowLink](get-show-link.md). После замены списка без ключа `show` метод `getShowLink` возвращает прежнюю ссылку, но в JSON ее нет. Чтобы ссылка на просмотр осталась в JSON, передайте ее в массиве под ключом `show`.

## Примеры

**Пример.** Код заменяет ссылки элемента и сохраняет ссылку на просмотр:

```php
<?php
use Bitrix\Main\Search\ResultItem;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$item = new ResultItem('Report.pdf', '/files/report.pdf');
$item->setLinks([
    'show' => $item->getShowLink(),
    'download' => '/files/report.pdf?download=y',
]);

echo json_encode($item->getLinks(), JSON_UNESCAPED_SLASHES);
```

Код выведет `{"show":"/files/report.pdf","download":"/files/report.pdf?download=y"}`.

## Смотрите также

- [ResultItem::addLink](add-link.md)
- [ResultItem::getLinks](get-links.md)
