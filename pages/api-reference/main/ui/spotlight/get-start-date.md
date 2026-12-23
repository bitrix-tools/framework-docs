---
title: Получить начало периода показа Spotlight::getStartDate
description: Метод Spotlight::getStartDate возвращает начало периода показа подсказки в Unix-времени или null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Spotlight::getStartDate` возвращает начало периода показа подсказки.

Сигнатура метода в классе `Bitrix\Main\UI\Spotlight`:

```php
public function getStartDate()
```

## Возвращаемое значение

Метод возвращает Unix-время, `int`, или `null`, если начало периода не задано.

## Примеры

**Пример.** Код читает начало периода до и после того, как его задали:

```php
<?php
use Bitrix\Main\UI\Spotlight;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$spotlight = new Spotlight('demo-documents-button');

var_dump($spotlight->getStartDate());

$spotlight->setStartDate(1700000000);
var_dump($spotlight->getStartDate());
```

Код выведет `NULL` и `int(1700000000)`.

## Смотрите также

- [Spotlight::setStartDate](set-start-date.md)
- [Spotlight::getEndDate](get-end-date.md)
