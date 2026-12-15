---
title: Получить класс правила Parameter::getClassName
description: Метод Parameter::getClassName возвращает имя класса, для аргументов которого работает правило автоподстановки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Parameter::getClassName` возвращает имя класса, для аргументов которого работает правило. Класс задают первым аргументом [конструктора](construct.md) или методом [setClassName](set-class-name.md).

Сигнатура метода в классе `Bitrix\Main\Engine\AutoWire\Parameter`:

```php
public function getClassName()
```

## Возвращаемое значение

Метод возвращает строку — имя класса в том виде, в котором его передали, в том числе с начальным `\`.

## Примеры

**Пример.** Код выводит класс правила:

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

echo $rule->getClassName();
```

Код выведет `DemoUnit`.

## Смотрите также

- [Parameter::setClassName](set-class-name.md)
- [Parameter::match](match.md)
