---
title: Обработать запрос к необъявленному действию FallbackActionInterface::fallbackAction
description: Метод FallbackActionInterface::fallbackAction получает имя действия, которого нет в контроллере, и возвращает результат вместо этого действия.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `FallbackActionInterface::fallbackAction` обрабатывает запрос к действию, которого нет в контроллере. Контроллер вызывает метод, когда не нашел ни метода действия, ни записи о действии в настройках. Подробнее о порядке поиска — в разделе [Как контроллер выбирает запасное действие](index.md#lifecycle).

Сигнатура метода в интерфейсе `Bitrix\Main\Engine\Contract\FallbackActionInterface`:

```php
public function fallbackAction($actionName);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| actionName\* | `string` | Задает имя действия из запроса. Контроллер передает имя в том виде, в каком его указали в запросе, без суффикса `Action` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает результат действия, как обычный метод действия. Метод [run](../../controller/run.md) контроллера возвращает это значение. Чтобы отказать в выполнении, добавьте ошибку методом `addError` и верните `null`.

## Особенности

- Контроллер передает в метод только аргумент `actionName`. Параметры запроса не попадают в другие аргументы метода — дополнительные аргументы получают значения по умолчанию. Если объявить дополнительный аргумент без значения по умолчанию, реализация завершится фатальной ошибкой PHP о несовместимом объявлении. Параметры запроса читайте методом [getSourceParametersList](../../controller/get-source-parameters-list.md) или [getRequest](../../controller/get-request.md) контроллера.
- Метод [forward](../../controller/forward.md) без третьего аргумента передает другому контроллеру параметры из `getSourceParametersList`. Поэтому действие, которому `fallbackAction` передал запрос, получает параметры исходного запроса.
- Пока выполняется метод, текущее действие контроллера называется `fallback`. Метод [getCurrentAction](../../controller/get-current-action.md) возвращает действие с этим именем, а не с именем из запроса.
- Не указывайте тип у параметра `$actionName`. В интерфейсе параметр без типа, и реализация с типом `string` завершится фатальной ошибкой PHP о несовместимом объявлении.
- Метод можно вызвать и как обычное действие по имени `fallback`. Тогда контроллер берет значение `actionName` из параметров запроса. Если параметра нет, контроллер добавляет ошибку `Could not find value for parameter {actionName}`.

## Примеры

**Пример.** Контроллер `DemoUnitController` заменил старое действие `show` новым действием `view`. Старый контроллер `DemoLegacyUnitController` передает запрос `show` новому контроллеру, а для других имен добавляет ошибку. Атрибуты `Rule\Prefilters([])` убирают фильтры по умолчанию, чтобы пример работал из консоли. Код выполняет действия `show` и `delete` у старого контроллера:

```php
<?php
use Bitrix\Main\Engine\ActionFilter\Attribute\Rule;
use Bitrix\Main\Engine\Contract\FallbackActionInterface;
use Bitrix\Main\Engine\Controller;
use Bitrix\Main\Error;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitController extends Controller
{
    #[Rule\Prefilters([])]
    public function viewAction(int $id)
    {
        return ['id' => $id];
    }
}

final class DemoLegacyUnitController extends Controller implements FallbackActionInterface
{
    private const RENAMED_ACTIONS = [
        'show' => 'view',
    ];

    #[Rule\Prefilters([])]
    public function fallbackAction($actionName)
    {
        $newName = self::RENAMED_ACTIONS[mb_strtolower($actionName)] ?? null;
        if ($newName === null)
        {
            $this->addError(new Error('Unknown action ' . $actionName, 'unknown_action'));

            return null;
        }

        return $this->forward(DemoUnitController::class, $newName);
    }
}

$controller = new DemoLegacyUnitController();

print_r($controller->run('show', [['id' => '15']]));
var_dump($controller->run('delete', [['id' => '15']]));

foreach ($controller->getErrors() as $error)
{
    echo $error->getCode() . PHP_EOL;
}
```

Код выведет:

```text
Array
(
    [id] => 15
)
NULL
unknown_action
```

Действие `view` получило параметр `id` из исходного запроса. Для имени `delete` метод `fallbackAction` добавил ошибку `unknown_action`.

## Смотрите также

- [Controller::forward](../../controller/forward.md)
- [Controller::run](../../controller/run.md)
- [Controller::getSourceParametersList](../../controller/get-source-parameters-list.md)
