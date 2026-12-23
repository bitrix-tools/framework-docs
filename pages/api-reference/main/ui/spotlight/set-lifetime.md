---
title: Задать срок жизни подсказки Spotlight::setLifetime
description: Метод Spotlight::setLifetime задает срок жизни подсказки в секундах. Значение 0 снимает ограничение.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Spotlight::setLifetime` задает срок жизни подсказки. Когда с даты активации проходит больше времени, [isAvailable](is-available.md) возвращает `false` для всех пользователей.

Сигнатура метода в классе `Bitrix\Main\UI\Spotlight`:

```php
public function setLifetime($lifetime)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| lifetime\* | `int` | Срок в секундах, от `0`. Значение `0` снимает ограничение |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод сохраняет только неотрицательное целое число. Другое значение, например строку, метод пропускает без ошибки, и остается прежний срок.
- Объект не сохраняет срок между запросами. Задавайте его перед каждой проверкой.

## Примеры

**Пример.** Код задает срок 14 дней, а затем передает строку вместо числа:

```php
<?php
use Bitrix\Main\UI\Spotlight;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$spotlight = new Spotlight('demo-documents-button');
$spotlight->setLifetime(14 * 86400);
$spotlight->setLifetime('0');

echo $spotlight->getLifetime();
```

Код выведет `1209600`. Строку метод не сохранил.

## Смотрите также

- [Spotlight::getLifetime](get-lifetime.md)
- [Spotlight::activate](activate.md)
- [Spotlight::setEndDate](set-end-date.md)
