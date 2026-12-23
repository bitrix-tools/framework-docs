---
title: Получить срок жизни подсказки Spotlight::getLifetime
description: Метод Spotlight::getLifetime возвращает срок жизни подсказки в секундах с даты активации.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Spotlight::getLifetime` возвращает срок жизни подсказки. Срок идет с даты активации.

Сигнатура метода в классе `Bitrix\Main\UI\Spotlight`:

```php
public function getLifetime()
```

## Возвращаемое значение

Метод возвращает срок в секундах, `int`. По умолчанию — `2592000`, то есть 30 дней. Значение `0` означает, что срок не ограничен.

## Примеры

**Пример.** Код читает срок жизни по умолчанию и переводит его в дни:

```php
<?php
use Bitrix\Main\UI\Spotlight;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$spotlight = new Spotlight('demo-documents-button');

echo $spotlight->getLifetime() / 86400;
```

Код выведет `30`.

## Смотрите также

- [Spotlight::setLifetime](set-lifetime.md)
- [Spotlight::getActivationDate](get-activation-date.md)
