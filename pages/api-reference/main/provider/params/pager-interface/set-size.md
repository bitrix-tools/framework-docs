---
title: Задать размер страницы PagerInterface::setSize
description: Метод PagerInterface::setSize задает размер страницы, как setLimit. Значение меньше единицы вызывает ArgumentException.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `PagerInterface::setSize` задает размер страницы — сколько элементов списка взять. По контракту интерфейса метод — синоним [setLimit](set-limit.md).

Сигнатура метода в интерфейсе `Bitrix\Main\Provider\Params\PagerInterface`:

```php
public function setSize(int $size): self;
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| size\* | `int` | Задает размер страницы. Значение — единица и больше |

## Возвращаемое значение

Метод возвращает объект с интерфейсом `PagerInterface`.

Реализация `Pager` возвращает тот же объект, поэтому вызовы можно объединять в цепочку.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Значение `size` меньше единицы. Реализация `Pager` передает в исключение текст `The limit should be a positive number`, как и `setLimit` |

## Особенности

Реализация `Pager` не пересчитывает смещение при смене размера. Если номер страницы задан методом [setPage](set-page.md) раньше, смещение останется рассчитанным по прежнему размеру.

После исключения реализация `Pager` сохраняет прежний размер страницы.

## Примеры

**Пример.** Код задает размер страницы 15 и выводит его, затем пытается задать нулевой размер и выводит текст исключения:

```php
<?php
use Bitrix\Main\ArgumentException;
use Bitrix\Main\Provider\Params\Pager;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$pager = new Pager();
$pager->setSize(15);
echo $pager->getLimit() . PHP_EOL;

try
{
    $pager->setSize(0);
}
catch (ArgumentException $exception)
{
    echo $exception->getMessage();
}
```

Код выведет `15` и `The limit should be a positive number`.

## Смотрите также

- [PagerInterface::setLimit](set-limit.md)
- [PagerInterface::getLimit](get-limit.md)
