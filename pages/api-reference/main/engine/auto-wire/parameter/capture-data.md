---
title: Найти значение в параметрах запроса Parameter::captureData
description: Метод Parameter::captureData ищет в параметрах запроса значение для функции-конструктора по имени <аргумент>Id и возвращает его в объекте Result.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Parameter::captureData` ищет в параметрах запроса значение для функции-конструктора. Метод [generateExternalName](generate-external-name.md) строит имя параметра. Ядро вызывает метод перед [constructValue](construct-value.md) и передает ему результат.

Сигнатура метода в классе `Bitrix\Main\Engine\AutoWire\Parameter`:

```php
public function captureData(\ReflectionParameter $parameter, array $sourceParameters, array $autoWiredParameters = [])
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| parameter\* | `\ReflectionParameter` | Задает аргумент действия |
| sourceParameters\* | `array` | Задает список источников параметров — массивов или объектов `\ArrayAccess`. Контроллер передает сюда список из [Controller::getSourceParametersList](../../controller/get-source-parameters-list.md) |
| autoWiredParameters | `array` | Задает все правила автоподстановки. Класс `Parameter` его не использует, параметр нужен наследникам. По умолчанию — пустой массив |

## Возвращаемое значение

Метод возвращает объект [Result](../../../result/index.md):

- если правило не читает запрос, то есть [getExternalNameConstructor](get-external-name-constructor.md) возвращает `null`, — успешный результат с пустыми данными,
- если метод нашел значение — успешный результат, данные — массив из одного значения,
- если значения нет ни в одном источнике — результат с ошибкой `Could not find value for {<имя параметра>}`.

## Особенности

Метод просматривает источники по порядку и берет значение из первого источника, где есть ключ. Ключ со значением `null` тоже подходит. Метод не приводит значение к типу, поэтому строка из запроса остается строкой.

## Примеры

**Пример.** Код ищет значение для аргумента `$unit` в двух источниках:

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

$found = $rule->captureData($argument, [['page' => '2'], ['unitId' => '7']]);
$missing = $rule->captureData($argument, [['id' => '7']]);

var_dump($found->getData());
echo implode(', ', $missing->getErrorMessages());
```

Код выведет:

```text
array(1) {
  [0]=>
  string(1) "7"
}
Could not find value for {unitId}
```

## Смотрите также

- [Parameter::constructValue](construct-value.md)
- [Parameter::generateExternalName](generate-external-name.md)
