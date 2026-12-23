---
title: Задать срок для новых пользователей Spotlight::setUserTimeSpan
description: Метод Spotlight::setUserTimeSpan задает срок в секундах до даты активации, который отделяет давних пользователей от новых.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Spotlight::setUserTimeSpan` задает срок, который отделяет давних пользователей от новых. Пользователь считается новым, если от его регистрации до активации прошло меньше этого срока или если он зарегистрировался после активации.

Сигнатура метода в классе `Bitrix\Main\UI\Spotlight`:

```php
public function setUserTimeSpan($userTimeSpan)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userTimeSpan\* | `int` | Срок в секундах, от `0` |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод сохраняет только неотрицательное целое число. Другое значение, например строку `'604800'`, метод пропускает без ошибки, и остается прежний срок.
- Срок не влияет на подсказку с типом `Spotlight::USER_TYPE_ALL`.
- Объект не сохраняет срок между запросами. Задавайте его перед каждой проверкой.

## Примеры

**Пример.** Код считает новыми пользователей, которые зарегистрировались меньше чем за неделю до активации или после нее:

```php
<?php
use Bitrix\Main\UI\Spotlight;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$spotlight = new Spotlight('demo-documents-button');
$spotlight->setUserType(Spotlight::USER_TYPE_NEW);
$spotlight->setUserTimeSpan(7 * 86400);

echo $spotlight->getUserTimeSpan();
```

Код выведет `604800`.

## Смотрите также

- [Spotlight::getUserTimeSpan](get-user-time-span.md)
- [Spotlight::setUserType](set-user-type.md)
