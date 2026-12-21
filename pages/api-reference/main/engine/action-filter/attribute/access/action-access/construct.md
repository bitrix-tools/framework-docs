---
title: Создать атрибут проверки прав ActionAccess::__construct
description: Конструктор ActionAccess принимает действие для проверки прав, класс стратегии проверки и настройки стратегии. Аргументы передают в записи атрибута над методом действия.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `ActionAccess::__construct` задает действие, право на которое проверит фильтр, и стратегию проверки. Аргументы конструктора передайте в записи атрибута над методом действия. Конструктор контроллера сам создает объект атрибута.

Сигнатура метода в классе `Bitrix\Main\Engine\ActionFilter\Attribute\Access\ActionAccess`:

```php
public function __construct(
    public readonly string|\UnitEnum $action,
    public readonly ?string $strategy = null,
    public readonly ?array $strategyArgs = null,
)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| action\* | `string\|\UnitEnum` | Задает действие из словаря прав модуля, например `ActionDictionary::ACTION_USER_FIELD_VIEW`. Можно передать вариант перечисления. Для перечисления со значениями фильтр возьмет значение варианта, для перечисления без значений — имя варианта |
| strategy | `?string` | Задает класс стратегии проверки — реализации [AccessCheckStrategyInterface](../../../access/access-check-strategy-interface/index.md). По умолчанию — `null`, тогда фильтр использует `Bitrix\Main\Engine\ActionFilter\Access\ItemIdFromRequestStrategy` |
| strategyArgs | `?array` | Задает настройки, которые фильтр передаст в метод стратегии [create](../../../access/access-check-strategy-interface/create.md). По умолчанию — `null`, тогда стратегия получит пустой массив |

Стратегия по умолчанию читает один ключ настроек — `itemIdRequestKey`. Ключ задает имя параметра запроса с идентификатором объекта, по умолчанию — `id`.

## Особенности

- Конструктор не проверяет аргументы. Фильтр проверяет класс стратегии, когда срабатывает перед действием. Если класса нет или он не реализует `AccessCheckStrategyInterface`, фильтр выбрасывает `Bitrix\Main\SystemException`, и контроллер не выполняет действие.
- После создания объекта аргументы доступны в публичных свойствах только для чтения `action`, `strategy` и `strategyArgs`.
- У атрибута есть флаг `Attribute::IS_REPEATABLE`, поэтому атрибут можно указать над методом несколько раз.

## Примеры

**Пример.** Стратегия `DemoAllowListStrategy` разрешает действие, только если идентификатор из запроса есть в списке. Стратегия получает имя параметра запроса и список из `strategyArgs`. Атрибут `Rule\Prefilters([])` убирает фильтры по умолчанию, чтобы пример работал из консоли. Код выполняет действие с идентификаторами `7` и `8`:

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
use Bitrix\Main\UserField\Access\UserFieldAccessController;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoAllowListStrategy implements AccessCheckStrategyInterface
{
    private function __construct(
        private readonly string $requestKey,
        private readonly array $allowedIds,
    )
    {
    }

    public static function create(AccessibleController $accessController, array $config): static
    {
        return new static($config['requestKey'] ?? 'id', $config['allowedIds'] ?? []);
    }

    public function check(string $action, array $requestData): bool
    {
        return in_array((int)($requestData[$this->requestKey] ?? 0), $this->allowedIds, true);
    }
}

final class DemoReportController extends Controller implements AccessCheckControllerInterface
{
    public function getAccessController(): AccessibleController
    {
        return UserFieldAccessController::getInstance(1);
    }

    #[Rule\Prefilters([])]
    #[ActionAccess(
        action: 'demo_report_view',
        strategy: DemoAllowListStrategy::class,
        strategyArgs: ['requestKey' => 'reportId', 'allowedIds' => [7]],
    )]
    public function viewAction()
    {
        return 'report';
    }
}

foreach (['7', '8'] as $reportId)
{
    $request = new HttpRequest(new Server($_SERVER), ['reportId' => $reportId], [], [], []);
    $controller = new DemoReportController($request);

    var_dump($controller->run('view', [[]]));
}
```

Код выведет `string(6) "report"` и `NULL`.

Для идентификатора `8` стратегия вернула `false`, и контроллер не выполнил действие.

## Смотрите также

- [ActionAccess::getFilters](get-filters.md)
- [AccessCheckStrategyInterface::create](../../../access/access-check-strategy-interface/create.md)
