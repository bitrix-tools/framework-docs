---
title: Получить функцию-конструктор Parameter::getConstructor
description: Метод Parameter::getConstructor возвращает функцию, которая создает объект для аргумента действия.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Parameter::getConstructor` возвращает функцию-конструктор правила. Функцию задают вторым аргументом [конструктора](construct.md) или методом [setConstructor](set-constructor.md). Метод [constructValue](construct-value.md) вызывает эту функцию.

Сигнатура метода в классе `Bitrix\Main\Engine\AutoWire\Parameter`:

```php
public function getConstructor()
```

## Возвращаемое значение

Метод возвращает объект `\Closure`.

## Примеры

**Пример.** Код вызывает функцию-конструктор правила напрямую:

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

$unit = ($rule->getConstructor())(DemoUnit::class, 5);

echo $unit->id;
```

Код выведет `5`.

## Смотрите также

- [Parameter::setConstructor](set-constructor.md)
- [Parameter::constructValue](construct-value.md)
