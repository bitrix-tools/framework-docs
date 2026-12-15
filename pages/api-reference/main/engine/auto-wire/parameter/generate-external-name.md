---
title: Построить имя параметра запроса Parameter::generateExternalName
description: Метод Parameter::generateExternalName вызывает функцию из getExternalNameConstructor и возвращает имя параметра запроса для аргумента действия.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Parameter::generateExternalName` строит имя параметра запроса, из которого [captureData](capture-data.md) берет значение. Он вызывает функцию из [getExternalNameConstructor](get-external-name-constructor.md) и передает ей свои аргументы.

Сигнатура метода в классе `Bitrix\Main\Engine\AutoWire\Parameter`:

```php
public function generateExternalName()
```

## Параметры

Сигнатура не объявляет параметров. Метод передает в функцию все аргументы вызова. Метод `captureData` передает один аргумент:

| Параметр | Тип | Описание |
| --- | --- | --- |
| parameter | `\ReflectionParameter` | Задает аргумент действия |

## Возвращаемое значение

Метод возвращает результат функции — строку. Функция по умолчанию возвращает `<имя аргумента>Id`, например `unitId` для аргумента `$unit`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\TypeError` | У правила нет функции имени, то есть функция-конструктор принимает меньше двух аргументов, а [setExternalNameConstructor](set-external-name-constructor.md) не вызывали |

## Примеры

**Пример.** Код строит имя параметра для аргумента `$unit` функцией по умолчанию:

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

$argument = (new \ReflectionFunction(static function (DemoUnit $unit)
{
}))->getParameters()[0];

echo $rule->generateExternalName($argument);
```

Код выведет `unitId`.

## Смотрите также

- [Parameter::setExternalNameConstructor](set-external-name-constructor.md)
- [Parameter::captureData](capture-data.md)
