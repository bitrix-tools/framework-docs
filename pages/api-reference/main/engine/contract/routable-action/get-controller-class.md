---
title: Получить класс контроллера RoutableAction::getControllerClass
description: Метод RoutableAction::getControllerClass возвращает имя класса контроллера, который выполнит действие из маршрута.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `RoutableAction::getControllerClass` возвращает имя класса контроллера, который выполнит действие. Ядро вызывает метод, когда запрос подошел к маршруту с этим классом действия.

Сигнатура метода в интерфейсе `Bitrix\Main\Engine\Contract\RoutableAction`:

```php
public static function getControllerClass();
```

## Возвращаемое значение

Метод возвращает строку — полное имя класса контроллера, например `DemoUnitController::class`. Класс должен наследовать [Controller](../../controller/index.md) и не должен быть абстрактным.

Если такого класса нет, он абстрактный или не наследует `Controller`, ядро не выполняет действие. Клиент получает JSON со статусом `error`. Вне режима отладки текст ошибки — `Internal server error.`

## Что учесть в реализации {#contract}

- Возвращайте класс контроллера из того же модуля, что и действие. Ядро подключает модуль класса действия, но не подключает модуль контроллера. Если контроллер принадлежит другому модулю, подключите этот модуль в методе через `Loader::includeModule`.
- Докблок интерфейса разрешает вернуть и объект контроллера. Возвращайте имя класса — тогда ядро само создаст контроллер.
- Метод возвращает один контроллер. Чтобы открыть действие по маршруту через другой контроллер, создайте наследника действия и переопределите в нем `getControllerClass`. Другой способ — укажите в маршруте массив из контроллера и имени действия.

## Примеры

**Пример.** Класс `DemoArchiveListAction` наследует действие `DemoUnitListAction` и выполняет ту же логику через другой контроллер. Код выводит контроллер каждого действия:

```php
<?php
use Bitrix\Main\Engine\Action;
use Bitrix\Main\Engine\Contract\RoutableAction;
use Bitrix\Main\Engine\Controller;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitController extends Controller
{
}

final class DemoArchiveController extends Controller
{
}

class DemoUnitListAction extends Action implements RoutableAction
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

final class DemoArchiveListAction extends DemoUnitListAction
{
    public static function getControllerClass()
    {
        return DemoArchiveController::class;
    }
}

echo DemoUnitListAction::getControllerClass() . PHP_EOL;
echo DemoArchiveListAction::getControllerClass();
```

Код выведет:

```text
DemoUnitController
DemoArchiveController
```

## Смотрите также

- [RoutableAction::getDefaultName](get-default-name.md)
- [Controller](../../controller/index.md)
- [Как ядро вызывает методы](index.md#calls)
