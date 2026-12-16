---
title: Получить смещение PagerInterface::getOffset
description: Метод PagerInterface::getOffset возвращает смещение — сколько элементов списка пропустить с начала. Провайдеры модулей читают смещение выборки этим методом.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `PagerInterface::getOffset` возвращает смещение — сколько элементов списка пропустить с начала. Провайдер, который принимает объект с интерфейсом, берет из него смещение выборки этим методом, а размер страницы — методом [getLimit](get-limit.md).

Сигнатура метода в интерфейсе `Bitrix\Main\Provider\Params\PagerInterface`:

```php
public function getOffset(): int;
```

## Возвращаемое значение

Метод возвращает целое число.

Реализация `Pager` возвращает значение, которое задали конструктор, [setOffset](set-offset.md) или [setPage](set-page.md). Конструктор `Pager` по умолчанию задает смещение `0`.

## Примеры

**Пример.** Функция принимает любой объект с интерфейсом `PagerInterface` и выводит номера первого и последнего элемента страницы. Код передает в нее четвертую страницу по 10 элементов:

```php
<?php
use Bitrix\Main\Provider\Params\Pager;
use Bitrix\Main\Provider\Params\PagerInterface;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

function formatRange(PagerInterface $pager): string
{
    $first = $pager->getOffset() + 1;
    $last = $pager->getOffset() + $pager->getLimit();

    return $first . '-' . $last;
}

$pager = new Pager(limit: 10);
$pager->setPage(4);

echo formatRange($pager);
```

Код выведет `31-40`.

## Смотрите также

- [PagerInterface::setOffset](set-offset.md)
- [PagerInterface::setPage](set-page.md)
- [PagerInterface::getLimit](get-limit.md)
