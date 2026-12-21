---
title: Создать объект для функции Binder::buildForFunction
description: Метод Binder::buildForFunction создает объект Binder, который подбирает аргументы функции и вызывает ее. Функцию передают замыканием или именем.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Binder::buildForFunction` создает объект, который подбирает аргументы функции и вызывает ее. Метод возвращает объект того класса, у которого его вызвали.

Сигнатура метода в классе `Bitrix\Main\Engine\AutoWire\Binder`:

```php
final public static function buildForFunction($callable, $configuration = [])
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| callable\* | `\Closure`, `string` | Задает функцию — замыкание или имя функции |
| configuration | `array` | Задает массив настроек. Ключ `sourceParameters` содержит источники параметров, как в методе [setSourcesParametersToMap](set-sources-parameters-to-map.md). По умолчанию — пустой массив |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает новый объект `Binder` или наследника, у которого вызвали метод.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\ReflectionException` | Функции с таким именем нет |
| `\TypeError` | Код передал массив вида `[$object, 'method']`. Для метода объекта вызывайте [buildForMethod](build-for-method.md) |

## Особенности

- Метод не подбирает аргументы. `Binder` подбирает их при первом вызове [invoke](invoke.md), [getArgs](get-args.md) или [getMethodParams](get-method-params.md).
- Через этот метод ядро вызывает функцию-обработчик маршрута. Ядро добавляет правила для аргументов с типами `Bitrix\Main\Routing\Route` и `Bitrix\Main\HttpRequest`, а источником делает значения параметров маршрута. Подробнее — в разделе [Типы обработчиков маршрутов](../../../../../framework/routing.md#route-handlers) статьи о роутинге.

## Примеры

**Пример.** Код вызывает замыкание с аргументами из настроек и функцию PHP по имени:

```php
<?php
use Bitrix\Main\Engine\AutoWire\Binder;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$binder = Binder::buildForFunction(
    static function (string $name, int $count = 1): string
    {
        return str_repeat($name, $count);
    },
    ['sourceParameters' => [['name' => 'ab', 'count' => '2']]]
);

echo $binder->invoke() . ' ';

echo Binder::buildForFunction('strtoupper')
    ->setSourcesParametersToMap([['string' => 'abc']])
    ->invoke()
;
```

Код выведет `abab ABC`.

## Смотрите также

- [Binder::buildForMethod](build-for-method.md)
- [Binder::invoke](invoke.md)
