---
title: Проверить право по идентификаторам пользователя и объекта AccessibleController::can
description: Статический метод AccessibleController::can проверяет, может ли пользователь выполнить действие с объектом. Пользователя и объект передают идентификаторами.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `AccessibleController::can` проверяет, может ли пользователь выполнить действие с объектом. Пользователя и объект передают идентификаторами, поэтому метод удобен там, где объекта контроллера еще нет.

Сигнатура метода в интерфейсе `Bitrix\Main\Access\AccessibleController`:

```php
public static function can($userId, string $action, $itemId = null, $params = null): bool;
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userId\* | `mixed` | Задает идентификатор пользователя, чье право нужно проверить |
| action\* | `string` | Задает строку действия, например `document_edit` |
| itemId | `mixed` | Задает идентификатор объекта. По умолчанию — `null` |
| params | `mixed` | Задает данные для правила проверки. По умолчанию — `null` |

Сигнатура PHP не объявляет типы параметров `userId`, `itemId` и `params`.

## Возвращаемое значение

Метод возвращает `true`, если действие разрешено, и `false`, если запрещено.

## Особенности

Реализация [BaseAccessController::can](../base-access-controller/can.md) приводит `userId` и `itemId` к `int`, получает контроллер методом `getInstance` и вызывает у него [checkByItemId](check-by-item-id.md). Значение `null` в `itemId` после приведения становится `0`. Если правила для строки действия нет, она выбрасывает исключение `Bitrix\Main\Access\Exception\UnknownActionException`.

## Примеры

**Пример.** Код проверяет право пользователя `1` на просмотр пользовательского поля `15` через контроллер пользовательских полей модуля `main`:

```php
<?php
use Bitrix\Main\UserField\Access\ActionDictionary;
use Bitrix\Main\UserField\Access\UserFieldAccessController;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_export(UserFieldAccessController::can(1, ActionDictionary::ACTION_USER_FIELD_VIEW, 15));
```

Если обработчики событий `onBeforeCheck` и `onAfterCheck` не меняют результат, код выведет `true`: правило просмотра пользовательского поля всегда разрешает действие.

## Смотрите также

- [AccessibleController::checkByItemId](check-by-item-id.md)
- [BaseAccessController::can](../base-access-controller/can.md)
