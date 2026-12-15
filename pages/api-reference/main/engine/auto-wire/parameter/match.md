---
title: Проверить, подходит ли правило аргументу Parameter::match
description: Метод Parameter::match проверяет, что тип аргумента действия — класс правила, его наследник или класс, который реализует интерфейс правила.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Parameter::match` проверяет, подходит ли правило аргументу действия. Ядро вызывает метод для каждого правила и каждого аргумента с типом-классом.

Сигнатура метода в классе `Bitrix\Main\Engine\AutoWire\Parameter`:

```php
public function match(\ReflectionParameter $parameter)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| parameter\* | `\ReflectionParameter` | Задает аргумент действия |

## Возвращаемое значение

Метод возвращает `true`, если тип аргумента:

- совпадает с классом [getClassName](get-class-name.md). Начальный `\` в имени класса правила не мешает,
- наследует класс правила или реализует интерфейс правила.

Метод возвращает `false`, если у аргумента нет типа, тип встроенный, например `int`, или составной, например `A|B`. Для типа, который допускает `null`, например `?DemoUnit`, результат такой же, как для `DemoUnit`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\ReflectionException` | Класса из типа аргумента не существует. Другой случай — класс правила [getClassName](get-class-name.md) не существует, а класс аргумента существует и не совпадает с ним по имени |

## Примеры

**Пример.** Код проверяет правило для интерфейса на аргументах разных типов:

```php
<?php
use Bitrix\Main\Engine\AutoWire\Parameter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

interface DemoMeasure
{
}

final class DemoUnit implements DemoMeasure
{
}

$rule = new Parameter(
    DemoMeasure::class,
    static function (string $className): DemoMeasure
    {
        return new $className();
    }
);

$arguments = (new \ReflectionFunction(static function (DemoUnit $unit, ?DemoMeasure $measure, int $id, $raw)
{
}))->getParameters();

foreach ($arguments as $argument)
{
    echo $argument->getName() . ':' . var_export($rule->match($argument), true) . ' ';
}
```

Код выведет `unit:true measure:true id:false raw:false`.

## Смотрите также

- [Parameter::getPriority](get-priority.md)
- [Parameter::getClassName](get-class-name.md)
