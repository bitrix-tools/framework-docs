---
title: AccessCheckControllerInterface — контроллер с проверкой прав на действия
description: Интерфейс Bitrix\Main\Engine\Contract\AccessCheckControllerInterface описывает контроллер, который отдает контроллер доступа для атрибута ActionAccess и фильтра AccessCheck.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Engine\Contract`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс `AccessCheckControllerInterface` описывает контроллер, который проверяет права на действия атрибутом [ActionAccess](../../action-filter/attribute/access/action-access/index.md). Атрибут подключает к действию фильтр `Bitrix\Main\Engine\ActionFilter\AccessCheck`. Фильтр получает у контроллера контроллер доступа [AccessibleController](../../../access/accessible-controller/index.md) и проверяет через него право пользователя.

Контроллер с атрибутом `ActionAccess` должен реализовать интерфейс `AccessCheckControllerInterface`. Если интерфейса нет, фильтр выбрасывает `Bitrix\Main\SystemException` с текстом `Controller ... must implement ... to use #[ActionAccess] attribute`. Контроллер перехватывает исключение, добавляет ошибку и не выполняет действие. Вне режима отладки ошибка содержит текст `Internal server error.` и код `0`.

Примеры контроллеров с этим интерфейсом — контроллер настроек почтовых ящиков модуля `mail` и базовый контроллер модуля `humanresources`.

## Методы интерфейса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [getAccessController](get-access-controller.md) | Возвращает контроллер доступа для проверки прав | |

## Как фильтр использует контроллер доступа {#filter}

Фильтр `AccessCheck` срабатывает перед действием:

1. Проверяет, что контроллер реализует `AccessCheckControllerInterface`.
2. Вызывает метод [getAccessController](get-access-controller.md) контроллера.
3. Передает контроллер доступа в метод [create](../../action-filter/access/access-check-strategy-interface/create.md) стратегии проверки. Стратегия проверяет право методами контроллера доступа.
4. Если стратегия запретила действие и контроллер доступа реализует [Errorable](../../../errorable/index.md), фильтр берет первую ошибку контроллера доступа.

Каждый атрибут `ActionAccess` над методом подключает свой фильтр. Поэтому при нескольких атрибутах фильтры вызывают `getAccessController` несколько раз. Подробнее о проверке — в разделе [Как фильтр проверяет право](../../action-filter/attribute/access/action-access/index.md#check) страницы атрибута.

## Примеры

**Пример.** Два контроллера проверяют право на просмотр пользовательского поля атрибутом `ActionAccess`. Контроллер `DemoFieldController` реализует интерфейс и возвращает контроллер доступа пользовательских полей модуля `main`. Контроллер `DemoNoAccessController` интерфейс не реализует. Атрибут `Rule\Prefilters([])` убирает фильтры по умолчанию, чтобы пример работал из консоли. Код выполняет действие `view` у обоих контроллеров:

```php
<?php
use Bitrix\Main\Access\AccessibleController;
use Bitrix\Main\Engine\ActionFilter\Attribute\Access\ActionAccess;
use Bitrix\Main\Engine\ActionFilter\Attribute\Rule;
use Bitrix\Main\Engine\Contract\AccessCheckControllerInterface;
use Bitrix\Main\Engine\Controller;
use Bitrix\Main\Engine\CurrentUser;
use Bitrix\Main\UserField\Access\ActionDictionary;
use Bitrix\Main\UserField\Access\UserFieldAccessController;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoFieldController extends Controller implements AccessCheckControllerInterface
{
    public function getAccessController(): AccessibleController
    {
        return UserFieldAccessController::getInstance((int)CurrentUser::get()->getId());
    }

    #[Rule\Prefilters([])]
    #[ActionAccess(ActionDictionary::ACTION_USER_FIELD_VIEW)]
    public function viewAction()
    {
        return 'view';
    }
}

final class DemoNoAccessController extends Controller
{
    #[Rule\Prefilters([])]
    #[ActionAccess(ActionDictionary::ACTION_USER_FIELD_VIEW)]
    public function viewAction()
    {
        return 'view';
    }
}

$controller = new DemoFieldController();
var_dump($controller->run('view', []));

$controller = new DemoNoAccessController();
var_dump($controller->run('view', []));
echo $controller->getErrors()[0]->getMessage();
```

Код выведет:

```text
string(4) "view"
NULL
Internal server error.
```

Правило просмотра пользовательских полей разрешает действие всем, поэтому первый контроллер выполнил действие. Второй контроллер не реализует интерфейс, и фильтр не дал выполнить действие.

## Смотрите также

- [ActionAccess](../../action-filter/attribute/access/action-access/index.md)
- [AccessCheckStrategyInterface](../../action-filter/access/access-check-strategy-interface/index.md)
- [AccessibleController](../../../access/accessible-controller/index.md)
- [BaseAccessController](../../../access/base-access-controller/index.md)
- [Controller](../../controller/index.md)
