---
title: Получить имя аргумента ExactParameter::getParameterName
description: Метод ExactParameter::getParameterName возвращает имя аргумента действия, для которого работает правило автоподстановки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ExactParameter::getParameterName` возвращает имя аргумента действия, которое правило получило вторым параметром конструктора. Правило срабатывает только для аргумента с этим именем.

Сигнатура метода в классе `Bitrix\Main\Engine\AutoWire\ExactParameter`:

```php
public function getParameterName()
```

## Возвращаемое значение

Метод возвращает строку — имя аргумента без знака `$`.

## Примеры

**Пример.** Код создает правило для аргумента `$unit` и выводит имя аргумента и класс правила:

```php
<?php
use Bitrix\Main\Engine\AutoWire\ExactParameter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnit
{
    public function __construct(public int $id)
    {
    }
}

$rule = new ExactParameter(
    DemoUnit::class,
    'unit',
    static function (string $className, int $id): DemoUnit
    {
        return new DemoUnit($id);
    }
);

echo $rule->getParameterName() . ' ' . $rule->getClassName();
```

Код выведет `unit DemoUnit`.

## Смотрите также

- [ExactParameter](index.md)
- [Controller::getAutoWiredParameters](../../controller/get-auto-wired-parameters.md)
