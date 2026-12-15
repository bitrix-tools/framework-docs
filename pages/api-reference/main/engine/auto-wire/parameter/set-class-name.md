---
title: Задать класс правила Parameter::setClassName
description: Метод Parameter::setClassName заменяет класс, для аргументов которого работает правило автоподстановки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Parameter::setClassName` заменяет класс, для аргументов которого работает правило. Конструктор вызывает метод сам.

Сигнатура метода в классе `Bitrix\Main\Engine\AutoWire\Parameter`:

```php
public function setClassName($className)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| className\* | `string` | Задает имя класса или интерфейса. Метод не проверяет, что класс существует |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает тот же объект `Parameter`.

## Особенности

Свойство класса объявлено с типом `string`. PHP приведет число к строке, а массив вызовет ошибку `TypeError`.

## Примеры

**Пример.** Код переносит правило с класса на интерфейс:

```php
<?php
use Bitrix\Main\Engine\AutoWire\Parameter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

interface DemoMeasure
{
}

final class DemoUnit implements DemoMeasure
{
}

$rule = new Parameter(
    DemoUnit::class,
    static function (string $className): DemoMeasure
    {
        return new $className();
    }
);

echo $rule->setClassName(DemoMeasure::class)->getClassName();
```

Код выведет `DemoMeasure`.

## Смотрите также

- [Parameter::getClassName](get-class-name.md)
- [Parameter::match](match.md)
