---
title: Создать правило автоподстановки Parameter::__construct
description: Конструктор Parameter создает правило автоподстановки по классу аргумента, функции-конструктору и функции, которая строит имя параметра запроса.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `Parameter::__construct` создает правило автоподстановки. Контроллер возвращает правила из методов [Controller::getAutoWiredParameters](../../controller/get-auto-wired-parameters.md) и [Controller::getPrimaryAutoWiredParameter](../../controller/get-primary-auto-wired-parameter.md).

Сигнатура метода в классе `Bitrix\Main\Engine\AutoWire\Parameter`:

```php
public function __construct(string $className, \Closure $constructor, ?\Closure $externalNameConstructor = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| className\* | `string` | Задает класс, для аргументов которого работает правило. Правило подходит и наследникам класса, и классам, которые реализуют интерфейс |
| constructor\* | `\Closure` | Задает функцию-конструктор, которая создает объект. Первым аргументом функция получает имя класса из типа аргумента действия, вторым — значение параметра запроса |
| externalNameConstructor | `\Closure` или `null` | Задает функцию, которая строит имя параметра запроса. Функция получает объект `\ReflectionParameter` аргумента действия и возвращает строку. По умолчанию — `null`, и правило строит имя `<имя аргумента>Id` |

## Особенности

Что делает правило, зависит от числа аргументов функции-конструктора:

- **Два и более аргумента.** Правило ищет в запросе значение и передает его во второй аргумент. Конструктор сохраняет `externalNameConstructor` или функцию по умолчанию. Приоритет правила — `2`.
- **Один аргумент или без аргументов.** Правило не читает запрос, функция получает только имя класса. Конструктор игнорирует `externalNameConstructor`, и метод [getExternalNameConstructor](get-external-name-constructor.md) вернет `null`. Приоритет правила — `1`.

Функция-конструктор получает только одно значение из запроса. Чтобы функция получила несколько значений по именам своих аргументов, используйте [ExactParameter](../exact-parameter/index.md).

## Примеры

**Пример.** Код создает два правила и выводит их приоритеты и имя параметра запроса для аргумента `$unit`:

```php
<?php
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

$currentRule = new Parameter(
    DemoUnit::class,
    static function (string $className): DemoUnit
    {
        return new $className(0);
    }
);

$argument = (new \ReflectionFunction(static function (DemoUnit $unit)
{
}))->getParameters()[0];

echo $rule->getPriority() . ' ' . $rule->generateExternalName($argument) . ' ' . $currentRule->getPriority();
```

Код выведет `2 unitId 1`.

## Смотрите также

- [Parameter](index.md)
- [ExactParameter](../exact-parameter/index.md)
- [Controller::getAutoWiredParameters](../../controller/get-auto-wired-parameters.md)
