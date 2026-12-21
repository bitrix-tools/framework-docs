---
title: AccessCheckStrategyInterface — стратегия проверки прав на действие
description: Интерфейс Bitrix\Main\Engine\ActionFilter\Access\AccessCheckStrategyInterface описывает стратегию, по которой фильтр AccessCheck проверяет право пользователя на действие контроллера.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Engine\ActionFilter\Access`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс `AccessCheckStrategyInterface` описывает стратегию проверки прав для атрибута [ActionAccess](../../attribute/access/action-access/index.md). Стратегия решает, какие данные запроса взять и каким методом контроллера доступа [AccessibleController](../../../../access/accessible-controller/index.md) проверить право.

Стратегия по умолчанию `Bitrix\Main\Engine\ActionFilter\Access\ItemIdFromRequestStrategy` берет идентификатор объекта из одного параметра запроса. Напишите свою стратегию, если право зависит от нескольких параметров, от родительского объекта или от модели объекта, которую нужно собрать по-особому.

Класс стратегии укажите в аргументе `strategy` атрибута `ActionAccess`, настройки — в аргументе `strategyArgs`.

## Методы интерфейса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [create](create.md) | Создает стратегию для контроллера доступа с настройками из атрибута. Статический метод | |
| [check](check.md) | Проверяет право на действие по параметрам запроса | |

## Как фильтр вызывает стратегию {#lifecycle}

Фильтр `Bitrix\Main\Engine\ActionFilter\AccessCheck` вызывает стратегию. Атрибут `ActionAccess` добавляет этот фильтр к действию. У фильтра нет своей страницы. Перед каждым выполнением действия фильтр:

1. Проверяет, что класс стратегии существует и реализует `AccessCheckStrategyInterface`. Если нет, фильтр выбрасывает `Bitrix\Main\SystemException`.
2. Создает стратегию методом [create](create.md). Фильтр передает в метод контроллер доступа из метода `getAccessController` контроллера и аргумент `strategyArgs` атрибута или пустой массив.
3. Вызывает [check](check.md) со строкой действия и параметрами GET и POST запроса контроллера.
4. Останавливает действие, если `check` вернул `false`.

## Реализации {#implementations}

| Класс | Модуль | Как проверяет право |
| --- | --- | --- |
| `Bitrix\Main\Engine\ActionFilter\Access\ItemIdFromRequestStrategy` | `main` | Берет идентификатор объекта из параметра запроса и вызывает [checkByItemId](../../../../access/accessible-controller/check-by-item-id.md) контроллера доступа. Имя параметра задает ключ настроек `itemIdRequestKey`, по умолчанию — `id`. Если значение не число, передает идентификатор `null`. Стратегия по умолчанию |
| `Bitrix\HumanResources\Access\Strategy\NodeAccessCheckStrategy` | `humanresources` | Собирает модель узла структуры компании из параметров запроса, которые перечислены в ключе настроек `requestKeys`, и вызывает [check](../../../../access/accessible-controller/check.md) контроллера доступа |

## Как написать свою стратегию {#extend}

1. Реализуйте интерфейс в своем классе.
2. В статическом методе [create](create.md) прочитайте настройки из массива `config` и верните объект стратегии. Сохраните контроллер доступа в свойстве, если стратегия проверяет право через него.
3. В методе [check](check.md) возьмите нужные параметры из массива `requestData`, приведите их к ожидаемому типу и верните `true` или `false`.

Параметры запроса приходят от пользователя как есть. Приводите идентификаторы к целому числу и не доверяйте значениям, которые не прошли проверку.

## Примеры

**Пример.** Стратегия `DemoAllIdsStrategy` проверяет право на каждый объект из списка идентификаторов через запятую. Если список пустой, стратегия запрещает действие. Атрибут `Rule\Prefilters([])` убирает фильтры по умолчанию, чтобы пример работал из консоли. Код выполняет действие со списком `15,16` и с пустым списком:

```php
<?php
use Bitrix\Main\Access\AccessibleController;
use Bitrix\Main\Engine\ActionFilter\Access\AccessCheckStrategyInterface;
use Bitrix\Main\Engine\ActionFilter\Attribute\Access\ActionAccess;
use Bitrix\Main\Engine\ActionFilter\Attribute\Rule;
use Bitrix\Main\Engine\Contract\AccessCheckControllerInterface;
use Bitrix\Main\Engine\Controller;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;
use Bitrix\Main\UserField\Access\ActionDictionary;
use Bitrix\Main\UserField\Access\UserFieldAccessController;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoAllIdsStrategy implements AccessCheckStrategyInterface
{
    private function __construct(
        private readonly AccessibleController $accessController,
        private readonly string $requestKey,
    )
    {
    }

    public static function create(AccessibleController $accessController, array $config): static
    {
        return new static($accessController, $config['requestKey'] ?? 'ids');
    }

    public function check(string $action, array $requestData): bool
    {
        $ids = array_filter(array_map('intval', explode(',', (string)($requestData[$this->requestKey] ?? ''))));
        if (empty($ids))
        {
            return false;
        }

        foreach ($ids as $id)
        {
            if (!$this->accessController->checkByItemId($action, $id))
            {
                return false;
            }
        }

        return true;
    }
}

final class DemoFieldController extends Controller implements AccessCheckControllerInterface
{
    public function getAccessController(): AccessibleController
    {
        return UserFieldAccessController::getInstance(1);
    }

    #[Rule\Prefilters([])]
    #[ActionAccess(ActionDictionary::ACTION_USER_FIELD_VIEW, DemoAllIdsStrategy::class)]
    public function listAction()
    {
        return 'fields';
    }
}

foreach (['15,16', ''] as $ids)
{
    $request = new HttpRequest(new Server($_SERVER), ['ids' => $ids], [], [], []);
    $controller = new DemoFieldController($request);

    var_dump($controller->run('list', [[]]));
}
```

Код выведет `string(6) "fields"` и `NULL`.

Контроллер доступа пользовательских полей разрешает просмотр любого поля, поэтому для списка `15,16` стратегия вернула `true`. Для пустого списка стратегия вернула `false`, и контроллер не выполнил действие.

## Смотрите также

- [ActionAccess](../../attribute/access/action-access/index.md)
- [AccessibleController](../../../../access/accessible-controller/index.md)
- [BaseAccessController](../../../../access/base-access-controller/index.md)
- [Base](../../base/index.md)
