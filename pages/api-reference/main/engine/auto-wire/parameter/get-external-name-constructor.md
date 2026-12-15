---
title: Получить функцию имени параметра Parameter::getExternalNameConstructor
description: Метод Parameter::getExternalNameConstructor возвращает функцию, которая строит имя параметра запроса по аргументу действия, или null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Parameter::getExternalNameConstructor` возвращает функцию, которая строит имя параметра запроса по аргументу действия. Метод [generateExternalName](generate-external-name.md) вызывает эту функцию.

Сигнатура метода в классе `Bitrix\Main\Engine\AutoWire\Parameter`:

```php
public function getExternalNameConstructor()
```

## Возвращаемое значение

Метод возвращает объект `\Closure` или `null`:

- функцию из [setExternalNameConstructor](set-external-name-constructor.md) или из третьего аргумента [конструктора](construct.md), если функция-конструктор принимает два и более аргумента,
- функцию по умолчанию, которая возвращает `<имя аргумента>Id`, если функция-конструктор принимает два и более аргумента, а третий аргумент конструктора не передали,
- `null`, если функция-конструктор принимает меньше двух аргументов и [setExternalNameConstructor](set-external-name-constructor.md) не вызывали. Конструктор в этом случае не сохраняет третий аргумент.

Значение `null` означает, что правило не читает запрос.

## Примеры

**Пример.** Код проверяет функцию имени у правил с разным числом аргументов функции-конструктора:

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

echo var_export($rule->getExternalNameConstructor() instanceof \Closure, true) . ' '
    . var_export($currentRule->getExternalNameConstructor(), true);
```

Код выведет `true NULL`.

## Смотрите также

- [Parameter::setExternalNameConstructor](set-external-name-constructor.md)
- [Parameter::generateExternalName](generate-external-name.md)
