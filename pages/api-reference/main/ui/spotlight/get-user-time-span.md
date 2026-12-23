---
title: Получить срок для новых пользователей Spotlight::getUserTimeSpan
description: Метод Spotlight::getUserTimeSpan возвращает срок в секундах, который отделяет давних пользователей от новых.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Spotlight::getUserTimeSpan` возвращает срок, который отделяет давних пользователей от новых. Класс отсчитывает его назад от даты активации.

Сигнатура метода в классе `Bitrix\Main\UI\Spotlight`:

```php
public function getUserTimeSpan()
```

## Возвращаемое значение

Метод возвращает срок в секундах, `int`. По умолчанию — `2592000`, то есть 30 дней.

## Примеры

**Пример.** Код читает срок по умолчанию и переводит его в дни:

```php
<?php
use Bitrix\Main\UI\Spotlight;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$spotlight = new Spotlight('demo-documents-button');

echo $spotlight->getUserTimeSpan() / 86400;
```

Код выведет `30`.

## Смотрите также

- [Spotlight::setUserTimeSpan](set-user-time-span.md)
- [Spotlight::setUserType](set-user-type.md)
