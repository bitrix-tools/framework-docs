---
title: Проверить несколько действий AccessibleController::batchCheck
description: Метод AccessibleController::batchCheck проверяет несколько действий с одной моделью объекта и возвращает ответ по каждому действию.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AccessibleController::batchCheck` проверяет несколько действий с одной моделью объекта и возвращает ответ по каждому действию.

Сигнатура метода в интерфейсе `Bitrix\Main\Access\AccessibleController`:

```php
public function batchCheck(array $request, AccessibleItem $item): array;
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| request\* | `array` | Задает действия для проверки. Ключ — строка действия, значение — данные для правила проверки |
| item\* | `Bitrix\Main\Access\AccessibleItem` | Задает модель объекта. В отличие от [check](check.md), `null` передать нельзя |

## Возвращаемое значение

Метод возвращает массив с теми же ключами, что у `request`. Значение — `true`, если действие разрешено, и `false`, если запрещено.

## Особенности

Реализация [BaseAccessController::batchCheck](../base-access-controller/batch-check.md) вызывает [check](check.md) для каждого действия по очереди. Если правила для одной из строк действия нет, она выбрасывает исключение `Bitrix\Main\Access\Exception\UnknownActionException` и не возвращает ответы по уже проверенным действиям.

## Примеры

**Пример.** Функция возвращает список разрешенных действий с объектом. Код передает функции контроллер пользовательских полей модуля `main` и модель поля `15`. У этого контроллера одно правило, поэтому код проверяет одно действие:

```php
<?php
use Bitrix\Main\Access\AccessibleController;
use Bitrix\Main\Access\AccessibleItem;
use Bitrix\Main\UserField\Access\ActionDictionary;
use Bitrix\Main\UserField\Access\Model\UserFieldModel;
use Bitrix\Main\UserField\Access\UserFieldAccessController;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

function getAllowedActions(AccessibleController $controller, array $actions, AccessibleItem $item): array
{
    $request = array_fill_keys($actions, null);

    return array_keys(array_filter($controller->batchCheck($request, $item)));
}

$controller = UserFieldAccessController::getInstance(1);

echo implode(', ', getAllowedActions(
    $controller,
    [ActionDictionary::ACTION_USER_FIELD_VIEW],
    UserFieldModel::createFromId(15)
));
```

Если обработчики событий `onBeforeCheck` и `onAfterCheck` не меняют результат, код выведет `user_field_view`.

## Смотрите также

- [AccessibleController::check](check.md)
- [BaseAccessController::batchCheck](../base-access-controller/batch-check.md)
