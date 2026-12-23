---
title: Получить имя действия RoutableAction::getDefaultName
description: Метод RoutableAction::getDefaultName возвращает имя, под которым контроллер подключает действие из маршрута.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `RoutableAction::getDefaultName` возвращает имя действия в контроллере. Когда запрос подошел к маршруту, ядро передает это имя контроллеру, класс которого вернул метод [getControllerClass](get-controller-class.md).

Сигнатура метода в интерфейсе `Bitrix\Main\Engine\Contract\RoutableAction`:

```php
public static function getDefaultName();
```

## Возвращаемое значение

Метод возвращает строку — ключ действия из метода [configureActions](../../controller/configure-actions.md) контроллера, например `list`. Контроллер сравнивает имена без учета регистра.

## Что учесть в реализации {#contract}

- Подключите класс действия в `configureActions` под этим именем. Если имени нет в настройках, контроллер не выполняет действие и добавляет ошибку с кодом `22002`. Контроллер с интерфейсом [FallbackActionInterface](../fallback-action-interface/index.md) вместо ошибки выполняет запасное действие.
- Не создавайте в контроллере метод с тем же именем и суффиксом `Action`, например `listAction`. Контроллер сначала ищет метод и, если находит, выполняет его вместо класса из маршрута.
- Возвращайте имя без суффикса `Action`.

## Примеры

**Пример.** Контроллер подключает два класса действий. Для `DemoUnitListAction` ключ совпадает с именем из `getDefaultName`, для `DemoUnitViewAction` — нет. Код запускает оба действия по имени из `getDefaultName`, как это делает роутер:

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
        return 'kg, m';
    }
}

final class DemoUnitViewAction extends Action implements RoutableAction
{
    public static function getControllerClass()
    {
        return DemoUnitController::class;
    }

    public static function getDefaultName()
    {
        return 'view';
    }

    public function run()
    {
        return 'kg';
    }
}

final class DemoUnitController extends Controller
{
    public function configureActions()
    {
        return [
            'list' => [
                'class' => DemoUnitListAction::class,
                'prefilters' => [],
            ],
            // Ключ не совпадает с именем view из getDefaultName
            'show' => [
                'class' => DemoUnitViewAction::class,
                'prefilters' => [],
            ],
        ];
    }
}

foreach ([DemoUnitListAction::class, DemoUnitViewAction::class] as $actionClass)
{
    $controllerClass = $actionClass::getControllerClass();
    $controller = new $controllerClass();

    var_dump($controller->run($actionClass::getDefaultName(), []));
    echo count($controller->getErrors()) . PHP_EOL;
}
```

Код выведет:

```text
string(5) "kg, m"
0
NULL
1
```

Второе действие не выполнилось, потому что в настройках контроллера нет имени `view`.

## Смотрите также

- [RoutableAction::getControllerClass](get-controller-class.md)
- [Controller::configureActions](../../controller/configure-actions.md)
- [Action::getName](../../action/get-name.md)
