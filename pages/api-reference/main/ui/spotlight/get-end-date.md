---
title: Получить конец периода показа Spotlight::getEndDate
description: Метод Spotlight::getEndDate возвращает конец периода показа подсказки в Unix-времени или null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Spotlight::getEndDate` возвращает конец периода показа подсказки.

Сигнатура метода в классе `Bitrix\Main\UI\Spotlight`:

```php
public function getEndDate()
```

## Возвращаемое значение

Метод возвращает Unix-время, `int`, или `null`, если конец периода не задавали.

## Примеры

**Пример.** Код читает конец периода до и после того, как его задали:

```php
<?php
use Bitrix\Main\UI\Spotlight;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$spotlight = new Spotlight('demo-documents-button');

var_dump($spotlight->getEndDate());

$spotlight->setEndDate(1700000000);
var_dump($spotlight->getEndDate());
```

Код выведет `NULL` и `int(1700000000)`.

## Смотрите также

- [Spotlight::setEndDate](set-end-date.md)
- [Spotlight::getStartDate](get-start-date.md)
