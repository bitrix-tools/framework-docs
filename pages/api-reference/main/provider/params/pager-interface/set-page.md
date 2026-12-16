---
title: Задать номер страницы PagerInterface::setPage
description: Метод PagerInterface::setPage задает номер страницы и пересчитывает смещение. Номер меньше единицы вызывает ArgumentException.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `PagerInterface::setPage` задает номер страницы и пересчитывает смещение. Номер первой страницы — единица. Чтобы задать смещение числом элементов, используйте метод [setOffset](set-offset.md).

Сигнатура метода в интерфейсе `Bitrix\Main\Provider\Params\PagerInterface`:

```php
public function setPage(int $page): self;
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| page\* | `int` | Задает номер страницы. Значение — единица и больше |

## Возвращаемое значение

Метод возвращает объект с интерфейсом `PagerInterface`.

Реализация `Pager` возвращает тот же объект, поэтому вызовы можно объединять в цепочку.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Значение `page` меньше единицы. Реализация `Pager` передает в исключение текст `The page should be a positive number` |

## Особенности

Контракт интерфейса требует пересчитать смещение, но формулу не задает.

Реализация `Pager` вычисляет смещение как `(page - 1) * limit` по размеру страницы на момент вызова. Номер страницы объект не хранит. Поэтому сначала задайте размер методом [setLimit](set-limit.md) или [setSize](set-size.md), затем номер страницы. Если поменять размер после `setPage`, смещение останется рассчитанным по прежнему размеру.

После исключения реализация `Pager` сохраняет прежнее смещение.

## Примеры

**Пример.** Код задает третью страницу по 20 элементов в двух порядках вызовов и выводит смещение. Во втором случае `setPage` считает смещение по размеру `50`, который конструктор `Pager` задает по умолчанию:

```php
<?php
use Bitrix\Main\Provider\Params\Pager;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$pager = new Pager();
$pager->setLimit(20)->setPage(3);
echo $pager->getOffset() . PHP_EOL;

$pager = new Pager();
$pager->setPage(3)->setLimit(20);
echo $pager->getOffset();
```

Код выведет `40` и `100`.

**Пример.** Код задает вторую страницу по 10 элементов, затем пытается задать нулевую. Код выводит текст исключения и смещение, которое осталось у объекта:

```php
<?php
use Bitrix\Main\ArgumentException;
use Bitrix\Main\Provider\Params\Pager;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$pager = new Pager(limit: 10);
$pager->setPage(2);

try
{
    $pager->setPage(0);
}
catch (ArgumentException $exception)
{
    echo $exception->getMessage() . PHP_EOL;
}

echo $pager->getOffset();
```

Код выведет `The page should be a positive number` и `10`.

## Смотрите также

- [PagerInterface::setOffset](set-offset.md)
- [PagerInterface::setLimit](set-limit.md)
- [PagerInterface::getOffset](get-offset.md)
