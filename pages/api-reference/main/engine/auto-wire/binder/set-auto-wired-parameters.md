---
title: Задать правила автоподстановки Binder::setAutoWiredParameters
description: Метод Binder::setAutoWiredParameters заменяет правила автоподстановки объекта Binder новым списком. Глобальные правила метод не меняет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Binder::setAutoWiredParameters` заменяет правила автоподстановки объекта. По правилам `Binder` создает объекты для аргументов с типом-классом. Метод очищает список правил объекта и добавляет каждое правило методом [appendAutoWiredParameter](append-auto-wired-parameter.md).

Сигнатура метода в классе `Bitrix\Main\Engine\AutoWire\Binder`:

```php
public function setAutoWiredParameters(array $parameters)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| parameters\* | [Parameter](../parameter/index.md)`[]` | Задает список правил — объекты этого класса или наследников, например [ExactParameter](../exact-parameter/index.md) |

## Возвращаемое значение

Метод возвращает тот же объект `Binder`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\TypeError` | Элемент массива — не объект `Parameter` |

## Особенности

- Метод не меняет глобальные правила из метода [registerGlobalAutoWiredParameter](register-global-auto-wired-parameter.md). `Binder` применяет их вместе с правилами объекта.
- Порядок правил с одинаковым приоритетом не определен. Место правила в массиве на него не влияет. Подробнее — в разделе [Как Binder подбирает значение аргумента](index.md#binding).
- Действие контроллера передает в этот метод правило из метода [getPrimaryAutoWiredParameter](../../controller/get-primary-auto-wired-parameter.md) и правила из метода [getAutoWiredParameters](../../controller/get-auto-wired-parameters.md) контроллера.

## Примеры

**Пример.** Код задает одно правило, затем заменяет его другим:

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

$binder =
    Binder::buildForFunction(
        static function (DemoUnit $unit): string
        {
            return $unit->code;
        }
    )
        ->setAutoWiredParameters([
            new Parameter(DemoUnit::class, static fn(string $className) => new $className('kg')),
        ])
;

$binder->setAutoWiredParameters([
    new Parameter(DemoUnit::class, static fn(string $className) => new $className('m')),
]);

echo count($binder->getAutoWiredParameters()) . ' ' . $binder->invoke();
```

Код выведет `1 m`.

## Смотрите также

- [Binder::appendAutoWiredParameter](append-auto-wired-parameter.md)
- [Binder::getAutoWiredParameters](get-auto-wired-parameters.md)
- [Parameter](../parameter/index.md)
