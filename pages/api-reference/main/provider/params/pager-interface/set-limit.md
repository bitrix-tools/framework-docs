---
title: Задать размер страницы PagerInterface::setLimit
description: Метод PagerInterface::setLimit задает размер страницы — сколько элементов списка взять. Значение меньше единицы вызывает ArgumentException.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `PagerInterface::setLimit` задает размер страницы — сколько элементов списка взять. Метод [setSize](set-size.md) делает то же самое.

Сигнатура метода в интерфейсе `Bitrix\Main\Provider\Params\PagerInterface`:

```php
public function setLimit(int $limit): self;
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| limit\* | `int` | Задает размер страницы. Значение — единица и больше |

## Возвращаемое значение

Метод возвращает объект с интерфейсом `PagerInterface`.

Реализация `Pager` возвращает тот же объект, поэтому вызовы можно объединять в цепочку.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Значение `limit` меньше единицы. Реализация `Pager` передает в исключение текст `The limit should be a positive number` |

## Особенности

Реализация `Pager` не пересчитывает смещение при смене размера. Если номер страницы задан методом [setPage](set-page.md) раньше, смещение останется рассчитанным по прежнему размеру.

После исключения реализация `Pager` сохраняет прежний размер страницы.

## Примеры

**Пример.** Код задает размер страницы 25, затем пытается задать нулевой размер. Код выводит текст исключения и размер, который остался у объекта:

```php
<?php
use Bitrix\Main\ArgumentException;
use Bitrix\Main\Provider\Params\Pager;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$pager = new Pager();
$pager->setLimit(25);

try
{
    $pager->setLimit(0);
}
catch (ArgumentException $exception)
{
    echo $exception->getMessage() . PHP_EOL;
}

echo $pager->getLimit();
```

Код выведет `The limit should be a positive number` и `25`.

## Смотрите также

- [PagerInterface::getLimit](get-limit.md)
- [PagerInterface::setSize](set-size.md)
- [PagerInterface::setPage](set-page.md)
