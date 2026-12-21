---
title: Задать настройки Binder::setConfiguration
description: Метод Binder::setConfiguration заменяет массив настроек объекта Binder целиком, вместе с источниками параметров в ключе sourceParameters.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Binder::setConfiguration` заменяет массив настроек объекта целиком. Источники параметров лежат в этом же массиве в ключе `sourceParameters`. Если в новом массиве нет этого ключа, объект теряет источники.

Сигнатура метода в классе `Bitrix\Main\Engine\AutoWire\Binder`:

```php
public function setConfiguration($configuration)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| configuration\* | `array` | Задает массив настроек. Ключ `sourceParameters` содержит источники параметров, как в методе [setSourcesParametersToMap](set-sources-parameters-to-map.md) |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает тот же объект `Binder`.

## Особенности

Если `Binder` уже подобрал аргументы, новые настройки на них не влияют. Подробнее — на странице [getArgs](get-args.md).

## Примеры

**Пример.** Код задает источник, затем заменяет настройки и выводит число источников до и после замены:

```php
<?php
use Bitrix\Main\Engine\AutoWire\Binder;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$binder =
    Binder::buildForFunction(
        static function (int $id = 0): int
        {
            return $id;
        }
    )
        ->setSourcesParametersToMap([['id' => 5]])
;

echo count($binder->getSourcesParametersToMap()) . ' ';

$binder->setConfiguration(['sourceParameters' => [['id' => 7], ['id' => 9]]]);

echo count($binder->getSourcesParametersToMap()) . ' ' . $binder->invoke();
```

Код выведет `1 2 7`.

## Смотрите также

- [Binder::getConfiguration](get-configuration.md)
- [Binder::setSourcesParametersToMap](set-sources-parameters-to-map.md)
