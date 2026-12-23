---
title: RoutableAction — класс действия для маршрута
description: 'Интерфейс Bitrix\Main\Engine\Contract\RoutableAction описывает класс действия, который можно указать обработчиком маршрута. Методы интерфейса возвращают класс контроллера и имя действия.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Engine\Contract`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс `RoutableAction` описывает класс действия, который можно указать обработчиком маршрута. Несколько контроллеров могут подключать одно и то же действие, поэтому роутер не определит по одному имени класса, какой контроллер запускать. Методы интерфейса возвращают класс контроллера и имя действия в нем.

Реализуйте интерфейс в наследнике класса [Action](../../action/index.md), если в маршруте указываете класс действия. Если указываете массив из контроллера и имени действия, например `[UnitController::class, 'list']`, интерфейс не нужен.

В ядре нет готовых классов с этим интерфейсом.

Подробнее о маршрутах — в разделе [Типы обработчиков маршрутов](../../../../../framework/routing.md#route-handlers) статьи «Роутинг».

## Методы интерфейса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [getControllerClass](get-controller-class.md) | Возвращает класс контроллера, который выполнит действие | |
| [getDefaultName](get-default-name.md) | Возвращает имя действия в контроллере | |

Оба метода статические. Ядро вызывает их до того, как создает контроллер и действие.

## Как ядро вызывает методы {#calls}

Файл ядра `/bitrix/routing_index.php` вызывает методы интерфейса, когда запрос подошел к маршруту, а обработчик маршрута — строка с именем класса. Ядро выполняет такие шаги:

1. Подключает модуль, которому принадлежит класс действия, и загружает этот класс.
2. Проверяет, что класс наследует [Action](../../action/index.md) и реализует `RoutableAction`.
3. Вызывает методы [getControllerClass](get-controller-class.md) и [getDefaultName](get-default-name.md).
4. Создает контроллер и запускает действие с полученным именем. При запуске действуют [фильтры контроллера](../../controller/configure-actions.md), как при обычном AJAX-запросе.

При AJAX-запросах к контроллеру ядро не вызывает методы интерфейса.

{% note warning "" %}

Подключите класс действия в методе `configureActions` под тем же именем, которое возвращает `getDefaultName`. Контроллер ищет действие только по имени и не проверяет, что нашел класс из маршрута. Если под этим именем нет нужного класса, контроллер выполнит другое действие или вернет ошибку.

{% endnote %}

## Ошибки в маршруте {#errors}

| Класс в маршруте | Какое исключение выбрасывает ядро |
| --- | --- |
| Наследует `Action`, но не реализует `RoutableAction` | `Bitrix\Main\SystemException` с текстом ``Action `...` should implement ... interface for being called in routing`` |
| Не существует или не наследует `Action`, даже если реализует `RoutableAction` | `Bitrix\Main\SystemException` с текстом ``Unknown controller `...` `` |
| Принадлежит модулю, который не установлен | `Bitrix\Main\LoaderException` |

## Как подключить действие к маршруту {#route}

Укажите класс действия в файле маршрутов, например `/local/routes/web.php`:

```php
use Bitrix\Main\Routing\RoutingConfigurator;
use Vendor\Demo\Action\UnitListAction;

return static function (RoutingConfigurator $routes) {
    $routes->get('/units/', UnitListAction::class);
};
```

## Примеры

**Пример.** Класс `DemoUnitListAction` возвращает список единиц измерения. Контроллер `DemoUnitController` подключает его под именем `list`. Пустой список фильтров нужен, чтобы пример работал из консоли. Код получает контроллер и имя действия методами интерфейса, как это делает роутер, и запускает действие:

```php
<?php
use Bitrix\Main\Engine\Action;
use Bitrix\Main\Engine\Contract\RoutableAction;
use Bitrix\Main\Engine\Controller;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitListAction extends Action implements RoutableAction
{
    public static function getControllerClass()
    {
        return DemoUnitController::class;
    }

    public static function getDefaultName()
    {
        return 'list';
    }

    public function run()
    {
        return ['units' => ['kg', 'm']];
    }
}

final class DemoUnitController extends Controller
{
    public function configureActions()
    {
        return [
            DemoUnitListAction::getDefaultName() => [
                'class' => DemoUnitListAction::class,
                'prefilters' => [],
            ],
        ];
    }
}

$controllerClass = DemoUnitListAction::getControllerClass();
$controller = new $controllerClass();
$result = $controller->run(DemoUnitListAction::getDefaultName(), []);

echo implode(', ', $result['units']);
```

Код выведет `kg, m`.

Код берет ключ для `configureActions` из метода `getDefaultName`, поэтому имя в маршруте и в контроллере всегда совпадает.

## Смотрите также

- [Action](../../action/index.md)
- [Controller::configureActions](../../controller/configure-actions.md)
- [Route::getController](../../../routing/route/get-controller.md)
- [Роутинг](../../../../../framework/routing.md)
