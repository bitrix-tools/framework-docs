---
title: Создать объект ServiceLocator::make
description: Метод ServiceLocator::make создает новый объект класса или сервиса и подставляет зависимости конструктора, не запоминая объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

**Доступно с версии:** 26.1300.0

{% endnote %}

Метод `ServiceLocator::make` создает новый объект класса или сервиса при каждом вызове. Зависимости конструктора метод подставляет так же, как [get](get.md). Созданный объект метод не запоминает и не берет из ранее созданных.

Через `make` ядро создает [консольные команды](../../../../framework/console-commands.md) модулей, [обработчики событий](../../../../framework/events.md#handler-interface) с интерфейсом `Bitrix\Main\EventHandlerInterface` и контроллер, имя класса которого передано в метод [Controller::forward](../../engine/controller/forward.md). Метод [get](get.md) создает через `make` сервис, которого еще нет.

Сигнатура метода в классе `Bitrix\Main\DI\ServiceLocator`:

```php
public function make(string $className): object
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| className\* | `string` | Задает имя класса, имя зарегистрированного интерфейса или код сервиса |

## Возвращаемое значение

Метод возвращает новый объект. Как метод создает объект, зависит от `className`.

| Случай | Что делает метод |
| --- | --- |
| Зарегистрированный интерфейс или абстрактный класс | Создает объект класса `className` из описания сервиса и подставляет зависимости по типам. Если задан `constructor`, вызывает функцию с аргументами из массива `constructorParams` |
| Другой зарегистрированный код | Вызывает функцию `constructor` без аргументов или создает объект `className` с аргументами из `constructorParams` |
| Незарегистрированное имя класса | Создает объект класса и подставляет в конструктор объекты по типам параметров |

Правила подстановки те же, что у метода [get](get.md). Каждый параметр конструктора должен иметь один именованный тип. Параметр со значением по умолчанию получает это значение. Для параметра без значения по умолчанию метод получает объект через `get` по имени типа.

## Особенности

Метод `make` создает новый объект, даже если сервис уже создан методом `get`. Метод `get` не возвращает объект, созданный через `make`.

Готовый объект, добавленный через [addInstance](add-instance.md), метод `make` не использует. Если код такого объекта совпадает с именем класса, метод создаст новый объект этого класса. Если код не является именем класса, метод выбросит исключение `ServiceNotFoundException`.

Зависимости конструктора метод получает через `get`. Поэтому зависимость-синглтон создается один раз и попадает во все объекты, созданные через `make`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\DI\Exception\ServiceNotFoundException` | Код не зарегистрирован, и класса с таким именем нет. Конструктор класса не публичный. У параметра конструктора нет именованного типа. У параметра без значения по умолчанию тип не указывает на существующий класс или интерфейс |
| `Bitrix\Main\DI\Exception\CircularDependencyException` | Классы зависят друг от друга по кругу |

## Примеры

**Пример.** Код создает два объекта класса `DemoUnitService`. Объекты разные, а зависимость `DemoUnitRepository` у них общая, потому что метод получает ее через `get`:

```php
<?php
use Bitrix\Main\DI\ServiceLocator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUnitRepository
{
}

class DemoUnitService
{
    public function __construct(public DemoUnitRepository $repository)
    {
    }
}

$serviceLocator = ServiceLocator::getInstance();
$first = $serviceLocator->make(DemoUnitService::class);
$second = $serviceLocator->make(DemoUnitService::class);

var_dump($first === $second);
var_dump($first->repository === $second->repository);
```

Код выведет `bool(false)` и `bool(true)`.

## Смотрите также

- [ServiceLocator::get](get.md)
- [ServiceLocator::addInstanceLazy](add-instance-lazy.md)
- [Сервис-локатор](../../../../framework/service-locator.md)
