---
title: Зарегистрировать глобальное правило автоподстановки Binder::registerGlobalAutoWiredParameter
description: Метод Binder::registerGlobalAutoWiredParameter регистрирует правило автоподстановки для всех объектов Binder до конца выполнения скрипта, в том числе для действий всех контроллеров.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Binder::registerGlobalAutoWiredParameter` регистрирует правило автоподстановки для всех объектов `Binder`. Правило действует до конца выполнения скрипта или до вызова [unRegisterGlobalAutoWiredParameter](un-register-global-auto-wired-parameter.md). Правило работает в действиях всех контроллеров и в функциях-обработчиках маршрутов.

Сигнатура метода в классе `Bitrix\Main\Engine\AutoWire\Binder`:

```php
public static function registerGlobalAutoWiredParameter(Parameter $parameter)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| parameter\* | [Parameter](../parameter/index.md) | Задает правило — объект этого класса или наследника, например [ExactParameter](../exact-parameter/index.md) |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод различает правила по объектам, а не по классам. Повторный вызов с тем же объектом не дублирует правило. Если передать два разных объекта `Parameter` для одного класса, метод регистрирует оба.
- `Binder` применяет глобальные правила вместе с правилами объекта. Порядок правил с одинаковым приоритетом не определен. Правило контроллера из [getAutoWiredParameters](../../controller/get-auto-wired-parameters.md) с тем же приоритетом может сработать и раньше глобального, и позже.
- Ядро само регистрирует глобальные правила для классов `PageNavigation`, [JsonPayload](../../json-payload/index.md) и [CurrentUser](../../current-user/index.md), когда выполняет контроллер методом [HttpApplication::runController](../../../http-application/run-controller.md).
- Правила для одного контроллера задавайте в его методе [getAutoWiredParameters](../../controller/get-auto-wired-parameters.md). Глобальное правило действует и в чужих контроллерах.

## Примеры

**Пример.** Код регистрирует правило, вызывает функцию и удаляет правило в блоке `finally`, чтобы не оставлять его другому коду:

```php
<?php
use Bitrix\Main\Engine\AutoWire\Binder;
use Bitrix\Main\Engine\AutoWire\Parameter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnit
{
    public function __construct(public int $id)
    {
    }
}

$rule = new Parameter(
    DemoUnit::class,
    static function (string $className, int $id): DemoUnit
    {
        return new $className($id);
    }
);

Binder::registerGlobalAutoWiredParameter($rule);
try
{
    $binder =
        Binder::buildForFunction(
            static function (DemoUnit $unit): int
            {
                return $unit->id;
            }
        )
            ->setSourcesParametersToMap([['unitId' => 12]])
    ;

    echo $binder->invoke();
}
finally
{
    Binder::unRegisterGlobalAutoWiredParameter($rule);
}
```

Код выведет `12`.

## Смотрите также

- [Binder::unRegisterGlobalAutoWiredParameter](un-register-global-auto-wired-parameter.md)
- [Binder::appendAutoWiredParameter](append-auto-wired-parameter.md)
- [Parameter](../parameter/index.md)
