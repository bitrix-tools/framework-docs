---
title: Задать значения аргументов Binder::setMethodParams
description: Метод Binder::setMethodParams задает значения аргументов функции вместо подобранных. Метод invoke передает их в функцию по порядку и не учитывает ключи массива.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Binder::setMethodParams` задает значения аргументов функции или метода вместо подобранных. После вызова `Binder` не подбирает аргументы из источников и правил. Метод [Action::setArguments](../../action/set-arguments.md) заменяет аргументы действия через `setMethodParams`.

Сигнатура метода в классе `Bitrix\Main\Engine\AutoWire\Binder`:

```php
final public function setMethodParams(array $params)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| params\* | `array` | Задает значения аргументов в порядке объявления, например `['id' => 5, 'mode' => 'full']` |

## Возвращаемое значение

Метод возвращает тот же объект `Binder`.

## Особенности

- Метод [invoke](invoke.md) передает значения в функцию по порядку элементов массива и не учитывает ключи. Например, из массива `['mode' => 'full', 'id' => 5]` метод передает `'full'` в первый аргумент. Перечисляйте значения в порядке объявления аргументов.
- Метод заменяет все значения. Если значений меньше, чем обязательных аргументов, [invoke](invoke.md) выбрасывает `\ArgumentCountError`. `Binder` не подставляет значения по умолчанию для пропущенных аргументов. PHP подставляет их сам, если пропущены последние аргументы.
- Метод не проверяет тип значений. `Binder` не применяет к ним атрибуты валидации аргументов.
- Метод [getMethodParams](get-method-params.md) возвращает массив как есть, с ключами, а метод [getArgs](get-args.md) — те же значения без ключей.

## Примеры

**Пример.** Код подбирает аргументы из источника, затем заменяет их:

```php
<?php
use Bitrix\Main\Engine\AutoWire\Binder;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$binder =
    Binder::buildForFunction(
        static function (int $id, string $mode = 'short'): string
        {
            return $id . ' ' . $mode;
        }
    )
        ->setSourcesParametersToMap([['id' => 5]])
;

echo $binder->invoke() . PHP_EOL;

$binder->setMethodParams(['id' => 7, 'mode' => 'full']);

echo $binder->invoke() . PHP_EOL;

$binder->setMethodParams(['id' => 9]);

echo $binder->invoke();
```

Код выведет:

```text
5 short
7 full
9 short
```

## Смотрите также

- [Binder::getMethodParams](get-method-params.md)
- [Action::setArguments](../../action/set-arguments.md)
