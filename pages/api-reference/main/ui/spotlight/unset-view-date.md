---
title: Удалить отметку о просмотре Spotlight::unsetViewDate
description: Метод Spotlight::unsetViewDate удаляет отметку о просмотре подсказки у одного пользователя.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Spotlight::unsetViewDate` удаляет отметку о просмотре подсказки у одного пользователя. После этого подсказку можно показать ему снова.

Сигнатура метода в классе `Bitrix\Main\UI\Spotlight`:

```php
public function unsetViewDate($userId)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userId\* | `int` | Идентификатор пользователя |

## Возвращаемое значение

Метод ничего не возвращает.

## Примеры

**Пример.** Код ставит отметку пользователю с идентификатором `1`, удаляет ее и проверяет результат:

```php
<?php
use Bitrix\Main\UI\Spotlight;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$spotlight = new Spotlight('demo-documents-button');
$spotlight->setViewDate(1);
$spotlight->unsetViewDate(1);

var_dump($spotlight->isViewed(1));
```

Код выведет `bool(false)`.

## Смотрите также

- [Spotlight::setViewDate](set-view-date.md)
- [Spotlight::isViewed](is-viewed.md)
