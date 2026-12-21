---
title: Получить контроллер доступа AccessCheckControllerInterface::getAccessController
description: Метод AccessCheckControllerInterface::getAccessController возвращает контроллер доступа AccessibleController, через который фильтр AccessCheck проверяет право на действие.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AccessCheckControllerInterface::getAccessController` возвращает контроллер доступа текущего пользователя. Через него фильтр `Bitrix\Main\Engine\ActionFilter\AccessCheck` проверяет право на действие с атрибутом [ActionAccess](../../action-filter/attribute/access/action-access/index.md).

Код приложения обычно не вызывает метод напрямую. Фильтр сам вызывает его перед каждым действием с атрибутом `ActionAccess`.

Сигнатура метода в интерфейсе `Bitrix\Main\Engine\Contract\AccessCheckControllerInterface`:

```php
public function getAccessController(): AccessibleController;
```

## Возвращаемое значение

Метод возвращает объект, который реализует интерфейс [Bitrix\Main\Access\AccessibleController](../../../access/accessible-controller/index.md). Обычно это контроллер доступа модуля — наследник [BaseAccessController](../../../access/base-access-controller/index.md). Получите его статическим методом [getInstance](../../../access/base-access-controller/get-instance.md) с идентификатором текущего пользователя.

Контроллер доступа проверяет право для того пользователя, которого ему передали. Фильтр не сверяет этого пользователя с пользователем запроса.

## Особенности

- Метод [getInstance](../../../access/base-access-controller/get-instance.md) хранит созданный контроллер доступа и для того же пользователя возвращает тот же объект. Поэтому повторные вызовы `getAccessController` не создают новых объектов.
- Если контроллер доступа реализует [Errorable](../../../errorable/index.md) и содержит ошибки, при отказе фильтр сохраняет первую ошибку контроллера доступа. Иначе фильтр создает ошибку с кодом `access_denied`.

## Примеры

**Пример.** Контроллер `DemoFieldController` возвращает контроллер доступа пользовательских полей модуля `main` для текущего пользователя. Код получает контроллер доступа и проверяет право на просмотр поля так же, как стратегия проверки по умолчанию:

```php
<?php
use Bitrix\Main\Access\AccessibleController;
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
}

$accessController = (new DemoFieldController())->getAccessController();

echo get_class($accessController) . PHP_EOL;
var_dump($accessController->checkByItemId(ActionDictionary::ACTION_USER_FIELD_VIEW, null));
```

Код выведет:

```text
Bitrix\Main\UserField\Access\UserFieldAccessController
bool(true)
```

## Смотрите также

- [ActionAccess](../../action-filter/attribute/access/action-access/index.md)
- [AccessibleController::checkByItemId](../../../access/accessible-controller/check-by-item-id.md)
- [BaseAccessController::getInstance](../../../access/base-access-controller/get-instance.md)
