---
title: AccessibleController — контроллер доступа
description: Интерфейс Bitrix\Main\Access\AccessibleController описывает контроллер доступа своей подсистемы прав. Проверяет право пользователя на действие с объектом, возвращает модель пользователя и фильтр доступных записей.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Access`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс `AccessibleController` описывает контроллер доступа — класс, который определяет, может ли пользователь выполнить действие с объектом, например прочитать или изменить документ. Контроллер создают для одного пользователя, у каждой подсистемы прав свой контроллер.

Интерфейс задает тип контроллера в системе прав. Контроллер принимают конструкторы [AbstractRule](../rule/abstract-rule/index.md) и [AbstractAccessFilter](../filter/abstract-access-filter/index.md), а также методы [createFromAction](../rule/factory/rule-controller-factory/create-from-action.md) фабрик [RuleFactory](../rule/rule-factory/index.md) и [FilterFactory](../filter/filter-factory/index.md). Если ваш код принимает контроллер, указывайте в типе параметра интерфейс, а не конкретный класс.

Свой контроллер пишут наследником абстрактного класса [BaseAccessController](../base-access-controller/index.md). Он реализует все методы интерфейса и находит правила и фильтры по строке действия. Так устроены, например, контроллеры модулей `tasks`, `catalog` и контроллер пользовательских полей `Bitrix\Main\UserField\Access\UserFieldAccessController` в модуле `main`.

## Методы интерфейса

| Метод | Описание | С версии |
| --- | --- | --- |
| [can](can.md) | Проверяет право пользователя на действие с объектом по идентификаторам. Статический метод | |
| [__construct](construct.md) | Создает контроллер для пользователя | |
| [getUser](get-user.md) | Возвращает модель пользователя, для которого создан контроллер | |
| [getEntityFilter](get-entity-filter.md) | Возвращает фильтр, который оставляет в выборке только доступные пользователю записи | |
| [checkByItemId](check-by-item-id.md) | Проверяет право на действие с объектом по идентификатору объекта | |
| [check](check.md) | Проверяет право на действие с моделью объекта | |
| [batchCheck](batch-check.md) | Проверяет несколько действий с одной моделью объекта | |

## Реализации

| Класс | Модуль | Собственные методы |
| --- | --- | --- |
| [BaseAccessController](../base-access-controller/index.md) | `main` | [getInstance](../base-access-controller/get-instance.md). Абстрактный класс. Модели пользователя и объекта загружают защищенные методы наследника `loadUser` и `loadItem` |

## Как принимать контроллер в своем коде

**Пример.** Функция принимает любой контроллер доступа и проверяет одно действие с объектом по идентификатору. Код передает функции контроллер пользовательских полей модуля `main`:

```php
<?php
use Bitrix\Main\Access\AccessibleController;
use Bitrix\Main\UserField\Access\ActionDictionary;
use Bitrix\Main\UserField\Access\UserFieldAccessController;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

function canDo(AccessibleController $controller, string $action, int $itemId): bool
{
    return $controller->checkByItemId($action, $itemId);
}

$controller = UserFieldAccessController::getInstance(1);

var_export(canDo($controller, ActionDictionary::ACTION_USER_FIELD_VIEW, 15));
```

Если обработчики событий `onBeforeCheck` и `onAfterCheck` не меняют результат, код выведет `true`: правило просмотра пользовательского поля `Bitrix\Main\UserField\Access\Rule\UserFieldViewRule` всегда разрешает действие.

## Смотрите также

- [BaseAccessController](../base-access-controller/index.md)
- [AbstractRule](../rule/abstract-rule/index.md)
- [AccessibleUser](../user/accessible-user/index.md)
- [AccessibleItem](../accessible-item/index.md)
- [Права доступа к задачам](../../../../modules/tasks/permissions.md)
