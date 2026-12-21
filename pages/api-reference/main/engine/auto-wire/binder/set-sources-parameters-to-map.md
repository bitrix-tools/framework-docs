---
title: Задать источники параметров Binder::setSourcesParametersToMap
description: Метод Binder::setSourcesParametersToMap задает список массивов или объектов ArrayAccess, из которых Binder берет значения аргументов по их именам.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Binder::setSourcesParametersToMap` задает источники параметров. Объект `Binder` берет из них значения аргументов по именам. Правила автоподстановки ищут в этих же источниках данные для своих функций-конструкторов, например параметр `unitId`.

Сигнатура метода в классе `Bitrix\Main\Engine\AutoWire\Binder`:

```php
public function setSourcesParametersToMap(array $parameters)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| parameters\* | `array` | Задает список источников. Источник — массив или объект `ArrayAccess`, ключи которого — имена параметров, например `[['id' => 5], ['id' => 7, 'code' => 'kg']]` |

## Возвращаемое значение

Метод возвращает тот же объект `Binder`.

## Особенности

- `Binder` просматривает источники по порядку и берет значение из первого источника, где есть ключ с именем аргумента. Если в первом источнике у ключа значение `null`, аргумент получает `null`.
- Метод заменяет прежний список. Чтобы добавить источник в конец, вызовите [appendSourcesParametersToMap](append-sources-parameters-to-map.md).
- Метод записывает список в ключ `sourceParameters` массива настроек, который возвращает метод [getConfiguration](get-configuration.md).
- Если `Binder` уже подобрал аргументы, новые источники на них не влияют. Подробнее — на странице [getArgs](get-args.md).
- Действие контроллера передает в этот метод результат метода [Controller::getSourceParametersList](../../controller/get-source-parameters-list.md).

## Примеры

**Пример.** Значение `id` есть в обоих источниках, и `Binder` берет его из первого. Значение `code` есть только во втором:

```php
<?php
use Bitrix\Main\Engine\AutoWire\Binder;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$binder =
    Binder::buildForFunction(
        static function (int $id, string $code): string
        {
            return $id . ' ' . $code;
        }
    )
        ->setSourcesParametersToMap([
            ['id' => 5],
            new \ArrayObject(['id' => 7, 'code' => 'kg']),
        ])
;

echo $binder->invoke();
```

Код выведет `5 kg`.

## Смотрите также

- [Binder::getSourcesParametersToMap](get-sources-parameters-to-map.md)
- [Binder::appendSourcesParametersToMap](append-sources-parameters-to-map.md)
- [Controller::setSourceParametersList](../../controller/set-source-parameters-list.md)
