---
title: Проверить право по идентификатору объекта AccessibleController::checkByItemId
description: Метод AccessibleController::checkByItemId проверяет право пользователя контроллера на действие с объектом, который передают идентификатором.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AccessibleController::checkByItemId` проверяет право пользователя контроллера на действие с объектом. Объект передают идентификатором, модель объекта загружает сам контроллер.

Сигнатура метода в интерфейсе `Bitrix\Main\Access\AccessibleController`:

```php
public function checkByItemId(string $action, ?int $itemId = null, $params = null): bool;
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| action\* | `string` | Задает строку действия, например `document_edit` |
| itemId | `?int` | Задает идентификатор объекта. По умолчанию — `null` |
| params | `mixed` | Задает данные для правила проверки. По умолчанию — `null` |

Сигнатура PHP не объявляет тип параметра `params`.

## Возвращаемое значение

Метод возвращает `true`, если действие разрешено, и `false`, если запрещено.

## Особенности

Реализация [BaseAccessController::checkByItemId](../base-access-controller/check-by-item-id.md) загружает модель объекта защищенным методом наследника `loadItem` и передает ее в [check](check.md). Если правила для строки действия нет, она выбрасывает исключение `Bitrix\Main\Access\Exception\UnknownActionException`.

## Примеры

**Пример.** Функция оставляет из списка идентификаторов только те объекты, с которыми пользователь контроллера может выполнить действие. Код передает функции контроллер пользовательских полей модуля `main`:

```php
<?php
use Bitrix\Main\Access\AccessibleController;
use Bitrix\Main\UserField\Access\ActionDictionary;
use Bitrix\Main\UserField\Access\UserFieldAccessController;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

function filterAllowedIds(AccessibleController $controller, string $action, array $itemIds): array
{
    $allowed = array_filter(
        $itemIds,
        static fn(int $itemId) => $controller->checkByItemId($action, $itemId)
    );

    return array_values($allowed);
}

$controller = UserFieldAccessController::getInstance(1);

echo implode(', ', filterAllowedIds($controller, ActionDictionary::ACTION_USER_FIELD_VIEW, [15, 16]));
```

Если обработчики событий `onBeforeCheck` и `onAfterCheck` не меняют результат, код выведет `15, 16`: правило просмотра пользовательского поля всегда разрешает действие.

## Смотрите также

- [AccessibleController::check](check.md)
- [AccessibleController::can](can.md)
- [BaseAccessController::checkByItemId](../base-access-controller/check-by-item-id.md)
