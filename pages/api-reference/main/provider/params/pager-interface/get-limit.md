---
title: Получить размер страницы PagerInterface::getLimit
description: Метод PagerInterface::getLimit возвращает размер страницы — сколько элементов списка взять. Провайдеры модулей читают лимит выборки этим методом.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `PagerInterface::getLimit` возвращает размер страницы — сколько элементов списка взять. Провайдер, который принимает объект с интерфейсом, берет из него лимит выборки этим методом.

Сигнатура метода в интерфейсе `Bitrix\Main\Provider\Params\PagerInterface`:

```php
public function getLimit(): int;
```

## Возвращаемое значение

Метод возвращает целое число.

Реализация `Pager` возвращает значение, которое задали конструктор, [setLimit](set-limit.md) или [setSize](set-size.md). Конструктор `Pager` по умолчанию задает размер `50`.

## Примеры

**Пример.** Код создает объект `Pager` без аргументов и с размером страницы 10 и выводит размер каждого:

```php
<?php
use Bitrix\Main\Provider\Params\Pager;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$defaultPager = new Pager();
$customPager = new Pager(limit: 10);

echo $defaultPager->getLimit() . ' ' . $customPager->getLimit();
```

Код выведет `50 10`.

## Смотрите также

- [PagerInterface::setLimit](set-limit.md)
- [PagerInterface::getOffset](get-offset.md)
