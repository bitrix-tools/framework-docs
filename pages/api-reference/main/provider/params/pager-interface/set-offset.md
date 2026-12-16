---
title: Задать смещение PagerInterface::setOffset
description: Метод PagerInterface::setOffset задает смещение — сколько элементов списка пропустить с начала. Отрицательное значение вызывает ArgumentException.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `PagerInterface::setOffset` задает смещение — сколько элементов списка пропустить с начала. Чтобы задать смещение номером страницы, используйте метод [setPage](set-page.md).

Сигнатура метода в интерфейсе `Bitrix\Main\Provider\Params\PagerInterface`:

```php
public function setOffset(int $offset): self;
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| offset\* | `int` | Задает число элементов, которые нужно пропустить. Значение — ноль и больше |

## Возвращаемое значение

Метод возвращает объект с интерфейсом `PagerInterface`.

Реализация `Pager` возвращает тот же объект, поэтому вызовы можно объединять в цепочку.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Значение `offset` меньше нуля. Реализация `Pager` передает в исключение текст `The offset should be a not negative number` |

## Особенности

Реализация `Pager` не требует, чтобы смещение было кратно размеру страницы.

После исключения реализация `Pager` сохраняет прежнее смещение.

## Примеры

**Пример.** Код задает смещение 35, затем пытается задать отрицательное. Код выводит текст исключения и смещение, которое осталось у объекта:

```php
<?php
use Bitrix\Main\ArgumentException;
use Bitrix\Main\Provider\Params\Pager;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$pager = new Pager(limit: 10);
$pager->setOffset(35);

try
{
    $pager->setOffset(-1);
}
catch (ArgumentException $exception)
{
    echo $exception->getMessage() . PHP_EOL;
}

echo $pager->getOffset();
```

Код выведет `The offset should be a not negative number` и `35`.

## Смотрите также

- [PagerInterface::getOffset](get-offset.md)
- [PagerInterface::setPage](set-page.md)
