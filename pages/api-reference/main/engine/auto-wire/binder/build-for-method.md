---
title: Создать объект для метода Binder::buildForMethod
description: Метод Binder::buildForMethod создает объект Binder, который подбирает аргументы метода объекта и вызывает его. Метод может быть закрытым или защищенным.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Binder::buildForMethod` создает объект, который подбирает аргументы метода объекта и вызывает его. Метод возвращает объект того класса, у которого его вызвали. Через этот метод действие контроллера создает объект `ControllerBinder` для метода действия.

Сигнатура метода в классе `Bitrix\Main\Engine\AutoWire\Binder`:

```php
final public static function buildForMethod($instance, $method, $configuration = [])
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| instance\* | `object` | Задает объект, метод которого нужно вызвать |
| method\* | `string` | Задает имя метода |
| configuration | `array` | Задает массив настроек. Ключ `sourceParameters` содержит источники параметров, как в методе [setSourcesParametersToMap](set-sources-parameters-to-map.md). По умолчанию — пустой массив |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает новый объект `Binder` или наследника, у которого вызвали метод.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\ReflectionException` | У объекта нет метода с таким именем. Сообщение — `Method <класс>::<метод>() does not exist` |

## Особенности

- `Binder` открывает доступ к закрытым и защищенным методам. Метод [invoke](invoke.md) вызывает их так же, как публичные.
- Передавайте объект, а не имя класса. С именем класса метод создает объект, но метод [invoke](invoke.md) выбрасывает `\TypeError` даже для статического метода.
- Если передать `null` вместо объекта, метод работает как [buildForFunction](build-for-function.md) и ищет функцию с именем из `method`.

## Примеры

**Пример.** Код вызывает закрытый метод объекта с аргументом из источника параметров:

```php
<?php
use Bitrix\Main\Engine\AutoWire\Binder;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoPriceCalculator
{
    private function calculate(int $quantity, float $price = 10.5): float
    {
        return $quantity * $price;
    }
}

$binder =
    Binder::buildForMethod(new DemoPriceCalculator(), 'calculate')
        ->setSourcesParametersToMap([['quantity' => '4']])
;

echo $binder->invoke();
```

Код выведет `42`.

## Смотрите также

- [Binder::buildForFunction](build-for-function.md)
- [Binder::getInstance](get-instance.md)
- [Action::getBinder](../../action/get-binder.md)
