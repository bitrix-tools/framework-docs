---
title: Получить приоритет правила Parameter::getPriority
description: Метод Parameter::getPriority возвращает приоритет правила автоподстановки — 2 для правила, которое читает значение из запроса, и 1 для остальных.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Parameter::getPriority` возвращает приоритет правила. Если аргументу действия подходят несколько правил, ядро проверяет их от большего приоритета к меньшему.

Сигнатура метода в классе `Bitrix\Main\Engine\AutoWire\Parameter`:

```php
public function getPriority()
```

## Возвращаемое значение

Метод возвращает целое число:

- `2`, если правило ищет значение в запросе, то есть [getExternalNameConstructor](get-external-name-constructor.md) возвращает функцию,
- `1`, если правило не читает запрос.

Правило [ExactParameter](../exact-parameter/index.md) возвращает на единицу больше.

## Особенности

Метод вычисляет приоритет при каждом вызове. Функция, которую задал метод [setExternalNameConstructor](set-external-name-constructor.md), повышает приоритет правила до `2`. Метод [setConstructor](set-constructor.md) не меняет приоритет, даже если у новой функции другое число аргументов.

## Примеры

**Пример.** Код создает правило без чтения запроса и повышает его приоритет функцией имени параметра:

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
    static function (string $className): DemoUnit
    {
        return new $className(0);
    }
);

echo $rule->getPriority() . ' ';

$rule->setExternalNameConstructor(static function (\ReflectionParameter $parameter): string
{
    return $parameter->getName() . 'Id';
});

echo $rule->getPriority();
```

Код выведет `1 2`.

## Смотрите также

- [Parameter::match](match.md)
- [Controller::getAutoWiredParameters](../../controller/get-auto-wired-parameters.md)
