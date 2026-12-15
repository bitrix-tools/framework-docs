---
title: Задать функцию имени параметра Parameter::setExternalNameConstructor
description: Метод Parameter::setExternalNameConstructor задает функцию, которая строит имя параметра запроса по аргументу действия. После вызова правило читает значение из запроса.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Parameter::setExternalNameConstructor` задает функцию, которая строит имя параметра запроса по аргументу действия. После вызова правило читает значение из запроса, а его приоритет становится `2`.

Сигнатура метода в классе `Bitrix\Main\Engine\AutoWire\Parameter`:

```php
public function setExternalNameConstructor(\Closure $externalNameConstructor)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| externalNameConstructor\* | `\Closure` | Задает функцию. Функция получает объект `\ReflectionParameter` аргумента действия и возвращает имя параметра запроса |

## Возвращаемое значение

Метод возвращает тот же объект `Parameter`.

## Особенности

Если функция-конструктор принимает один аргумент, функция не получит найденное значение. Ядро передаст значение вторым аргументом, а PHP отбросит лишний аргумент. При этом правило сработает, только если параметр есть в запросе.

## Примеры

**Пример.** Код задает правилу имя параметра `<имя аргумента>_code`:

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

$rule->setExternalNameConstructor(static function (\ReflectionParameter $parameter): string
{
    return $parameter->getName() . '_code';
});

$argument = (new \ReflectionFunction(static function (DemoUnit $unit)
{
}))->getParameters()[0];

echo $rule->generateExternalName($argument);
```

Код выведет `unit_code`.

## Смотрите также

- [Parameter::getExternalNameConstructor](get-external-name-constructor.md)
- [Parameter::generateExternalName](generate-external-name.md)
- [Parameter::__construct](construct.md)
