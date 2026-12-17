---
title: Задать тип элемента ResultItem::setType
description: Метод ResultItem::setType задает тип элемента результата поиска, например file или folder.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ResultItem::setType` задает тип элемента, например `file` или `folder`. Тип нужен, если одно действие возвращает элементы разных видов. В JSON тип попадает в ключ `type`. Задавать тип необязательно.

Сигнатура метода в классе `Bitrix\Main\Search\ResultItem`:

```php
public function setType($type)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| type\* | `string` | Задает тип элемента. Метод сохраняет значение без проверки |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает тот же объект `ResultItem`, чтобы продолжить цепочку вызовов.

## Примеры

**Пример.** Код создает два элемента разных типов и выводит название и тип каждого:

```php
<?php
use Bitrix\Main\Search\ResultItem;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$items = [
    (new ResultItem('Reports', '/files/reports/'))->setType('folder'),
    (new ResultItem('Report.pdf', '/files/reports/report.pdf'))->setType('file'),
];

foreach ($items as $item)
{
    echo $item->getTitle() . ' — ' . $item->getType() . PHP_EOL;
}
```

Код выведет:

```text
Reports — folder
Report.pdf — file
```

## Смотрите также

- [ResultItem::getType](get-type.md)
