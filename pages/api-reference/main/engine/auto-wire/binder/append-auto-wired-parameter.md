---
title: Добавить правило автоподстановки Binder::appendAutoWiredParameter
description: Метод Binder::appendAutoWiredParameter добавляет правило автоподстановки в конец списка правил объекта Binder.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Binder::appendAutoWiredParameter` добавляет правило автоподстановки в конец списка правил объекта. Правило работает только для этого объекта `Binder`.

Сигнатура метода в классе `Bitrix\Main\Engine\AutoWire\Binder`:

```php
public function appendAutoWiredParameter(Parameter $parameter)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| parameter\* | [Parameter](../parameter/index.md) | Задает правило — объект этого класса или наследника, например [ExactParameter](../exact-parameter/index.md) |

## Возвращаемое значение

Метод возвращает тот же объект `Binder`.

## Особенности

- Метод не проверяет повторы. Если добавить одно правило дважды, список содержит его два раза.
- Место правила в списке не задает порядок среди правил с тем же приоритетом — этот порядок не определен. Чтобы правило сработало раньше других, у него должен быть больший приоритет. Метод [Parameter::getPriority](../parameter/get-priority.md) возвращает приоритет правила.
- Этим методом ядро добавляет правила, по которым функция-обработчик маршрута получает объекты `Bitrix\Main\Routing\Route` и `Bitrix\Main\HttpRequest`.

## Примеры

**Пример.** Код добавляет два правила для разных классов:

```php
<?php
use Bitrix\Main\Engine\AutoWire\Binder;
use Bitrix\Main\Engine\AutoWire\Parameter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnit
{
    public function __construct(public string $code)
    {
    }
}

final class DemoStore
{
    public function __construct(public string $name)
    {
    }
}

$binder =
    Binder::buildForFunction(
        static function (DemoUnit $unit, DemoStore $store): string
        {
            return $store->name . ': ' . $unit->code;
        }
    )
        ->appendAutoWiredParameter(new Parameter(DemoUnit::class, static fn(string $className) => new $className('kg')))
        ->appendAutoWiredParameter(new Parameter(DemoStore::class, static fn(string $className) => new $className('main')))
;

echo $binder->invoke();
```

Код выведет `main: kg`.

## Смотрите также

- [Binder::setAutoWiredParameters](set-auto-wired-parameters.md)
- [Binder::registerGlobalAutoWiredParameter](register-global-auto-wired-parameter.md)
