---
title: Получить правила автоподстановки Binder::getAutoWiredParameters
description: Метод Binder::getAutoWiredParameters возвращает правила автоподстановки объекта Binder без глобальных правил.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Binder::getAutoWiredParameters` возвращает правила автоподстановки объекта. Это правила, которые добавили методы [setAutoWiredParameters](set-auto-wired-parameters.md) и [appendAutoWiredParameter](append-auto-wired-parameter.md), в порядке добавления.

Сигнатура метода в классе `Bitrix\Main\Engine\AutoWire\Binder`:

```php
public function getAutoWiredParameters()
```

## Возвращаемое значение

Метод возвращает массив объектов [Parameter](../parameter/index.md). Если правил нет, метод возвращает пустой массив.

## Особенности

Массив не содержит глобальных правил из метода [registerGlobalAutoWiredParameter](register-global-auto-wired-parameter.md), хотя `Binder` их применяет.

## Примеры

**Пример.** Код регистрирует глобальное правило, добавляет правило объекта и выводит число правил объекта. В блоке `finally` код удаляет глобальное правило:

```php
<?php
use Bitrix\Main\Engine\AutoWire\Binder;
use Bitrix\Main\Engine\AutoWire\Parameter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnit
{
}

$globalRule = new Parameter(DemoUnit::class, static fn(string $className) => new $className());

Binder::registerGlobalAutoWiredParameter($globalRule);
try
{
    $binder =
        Binder::buildForFunction(
            static function (DemoUnit $unit): string
            {
                return get_class($unit);
            }
        )
            ->appendAutoWiredParameter(new Parameter(DemoUnit::class, static fn(string $className) => new $className()))
    ;

    echo count($binder->getAutoWiredParameters());
}
finally
{
    Binder::unRegisterGlobalAutoWiredParameter($globalRule);
}
```

Код выведет `1`.

## Смотрите также

- [Binder::setAutoWiredParameters](set-auto-wired-parameters.md)
- [Controller::getAutoWiredParameters](../../controller/get-auto-wired-parameters.md)
