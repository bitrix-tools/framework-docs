---
title: Проверить право для модели объекта AccessibleController::check
description: Метод AccessibleController::check проверяет право пользователя контроллера на действие с моделью объекта. Правило проверки может вызвать его, чтобы проверить другое действие.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AccessibleController::check` проверяет право пользователя контроллера на действие с моделью объекта. Правило проверки может вызвать метод у своего контроллера, чтобы проверить другое действие. Так поступают, например, правила модуля `tasks`.

Сигнатура метода в интерфейсе `Bitrix\Main\Access\AccessibleController`:

```php
public function check(string $action, ?AccessibleItem $item = null, $params = null): bool;
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| action\* | `string` | Задает строку действия, например `document_edit` |
| item | `?Bitrix\Main\Access\AccessibleItem` | Задает модель объекта. По умолчанию — `null` |
| params | `mixed` | Задает данные для правила проверки. По умолчанию — `null` |

Сигнатура PHP не объявляет тип параметра `params`.

## Возвращаемое значение

Метод возвращает `true`, если действие разрешено, и `false`, если запрещено.

## Особенности

Реализация [BaseAccessController::check](../base-access-controller/check.md) находит класс правила по строке действия, отправляет события `onBeforeCheck` и `onAfterCheck` и возвращает ответ правила или обработчика события. Если правила для строки действия нет, она выбрасывает исключение `Bitrix\Main\Access\Exception\UnknownActionException` раньше, чем отправляет события. Если обработчики события `onBeforeCheck` разрешили или запретили действие, она не вызывает правило.

## Примеры

**Пример.** Функция проверяет действие и возвращает `false` вместо исключения, если у контроллера нет правила для строки действия. Код проверяет через контроллер пользовательских полей модуля `main` действие `user_field_view` и действие `user_field_delete`, для которого правила нет:

```php
<?php
use Bitrix\Main\Access\AccessibleController;
use Bitrix\Main\Access\AccessibleItem;
use Bitrix\Main\Access\Exception\UnknownActionException;
use Bitrix\Main\UserField\Access\ActionDictionary;
use Bitrix\Main\UserField\Access\Model\UserFieldModel;
use Bitrix\Main\UserField\Access\UserFieldAccessController;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

function checkOrDeny(AccessibleController $controller, string $action, ?AccessibleItem $item): bool
{
    try
    {
        return $controller->check($action, $item);
    }
    catch (UnknownActionException $exception)
    {
        return false;
    }
}

$controller = UserFieldAccessController::getInstance(1);
$field = UserFieldModel::createFromId(15);

var_export(checkOrDeny($controller, ActionDictionary::ACTION_USER_FIELD_VIEW, $field));
echo ' ';
var_export(checkOrDeny($controller, 'user_field_delete', $field));
```

Если обработчики событий `onBeforeCheck` и `onAfterCheck` не меняют результат, код выведет `true false`.

## Смотрите также

- [AccessibleController::batchCheck](batch-check.md)
- [AccessibleController::checkByItemId](check-by-item-id.md)
- [BaseAccessController::check](../base-access-controller/check.md)
