---
title: Задать функцию-конструктор Parameter::setConstructor
description: Метод Parameter::setConstructor заменяет функцию, которая создает объект для аргумента действия. Функцию имени параметра и приоритет он не меняет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Parameter::setConstructor` заменяет функцию-конструктор правила. Конструктор правила вызывает метод сам.

Сигнатура метода в классе `Bitrix\Main\Engine\AutoWire\Parameter`:

```php
public function setConstructor(\Closure $constructor)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| constructor\* | `\Closure` | Задает функцию, которая создает объект. Функция получает имя класса и данные из [captureData](capture-data.md) |

## Возвращаемое значение

Метод возвращает тот же объект `Parameter`.

## Особенности

Метод не пересчитывает функцию имени параметра. Только [конструктор](construct.md) учитывает число аргументов функции. Если правило читало значение из запроса, оно продолжит его читать, и приоритет [getPriority](get-priority.md) останется прежним. Чтобы правило начало читать запрос, вызовите [setExternalNameConstructor](set-external-name-constructor.md).

## Примеры

**Пример.** Код заменяет функцию-конструктор и показывает, что приоритет не изменился:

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

$rule->setConstructor(static function (string $className): DemoUnit
{
    return new $className(0);
});

echo $rule->getPriority();
```

Код выведет `2`.

## Смотрите также

- [Parameter::getConstructor](get-constructor.md)
- [Parameter::setExternalNameConstructor](set-external-name-constructor.md)
