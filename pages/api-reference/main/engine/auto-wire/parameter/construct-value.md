---
title: Создать объект для аргумента Parameter::constructValue
description: Метод Parameter::constructValue вызывает функцию-конструктор с именем класса аргумента и значением из captureData и возвращает созданный объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Parameter::constructValue` вызывает функцию-конструктор и возвращает ее результат. Ядро передает результат в аргумент действия.

Сигнатура метода в классе `Bitrix\Main\Engine\AutoWire\Parameter`:

```php
public function constructValue(\ReflectionParameter $parameter, Result $captureResult, $newThis = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| parameter\* | `\ReflectionParameter` | Задает аргумент действия |
| captureResult\* | [Bitrix\Main\Result](../../../result/index.md) | Задает результат [captureData](capture-data.md). Метод передает данные результата в функцию после имени класса |
| newThis | `object` или `null` | Задает объект для привязки функции. Контроллер передает себя. По умолчанию — `null` |

## Возвращаемое значение

Метод возвращает то, что вернула функция-конструктор, обычно объект или `null`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\Engine\AutoWire\BinderArgumentException` | У аргумента нет типа-класса. Сообщение — `Could not retrieve \ReflectionClass for <имя аргумента>.` |

## Особенности

- Первым аргументом функция получает имя класса из типа аргумента действия, а не класс правила. Если правило создали для `DemoUnit`, а аргумент объявили с типом `DemoWeightUnit`, функция получит `DemoWeightUnit`.
- Аргумент `newThis` не влияет на результат — метод не привязывает функцию к объекту. Функция, которую объявили вне класса без `static`, не получит `$this`. Функция, которую объявили внутри метода контроллера, уже привязана к контроллеру.

## Примеры

**Пример.** Код создает объект для аргумента, тип которого — наследник класса правила:

```php
<?php
use Bitrix\Main\Engine\AutoWire\Parameter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUnit
{
    public function __construct(public int $id)
    {
    }
}

final class DemoWeightUnit extends DemoUnit
{
}

$rule = new Parameter(
    DemoUnit::class,
    static function (string $className, int $id): DemoUnit
    {
        return new $className($id);
    }
);

$argument = (new \ReflectionFunction(static function (DemoWeightUnit $weight)
{
}))->getParameters()[0];

$captureResult = $rule->captureData($argument, [['weightId' => '7']]);
$unit = $rule->constructValue($argument, $captureResult);

echo get_class($unit) . ' ' . $unit->id;
```

Код выведет `DemoWeightUnit 7`.

## Смотрите также

- [Parameter::captureData](capture-data.md)
- [Parameter::getConstructor](get-constructor.md)
