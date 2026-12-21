---
title: Получить источники параметров Binder::getSourcesParametersToMap
description: Метод Binder::getSourcesParametersToMap возвращает список источников, из которых Binder берет значения аргументов, или пустой массив.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Binder::getSourcesParametersToMap` возвращает список источников параметров из ключа `sourceParameters` массива настроек.

Сигнатура метода в классе `Bitrix\Main\Engine\AutoWire\Binder`:

```php
public function getSourcesParametersToMap()
```

## Возвращаемое значение

Метод возвращает массив источников в том порядке, в каком `Binder` их просматривает. Если источники не задавали или задали пустой список, метод возвращает пустой массив.

## Особенности

Если ключа `sourceParameters` в настройках нет, PHP выдает предупреждение `Undefined array key "sourceParameters"`. Стандартный обработчик ошибок продукта при настройках по умолчанию предупреждение не выводит, но собственный обработчик из `set_error_handler` его получает. Чтобы предупреждения не было, задайте источники методом [setSourcesParametersToMap](set-sources-parameters-to-map.md), даже пустым списком.

## Примеры

**Пример.** Код добавляет два источника и выводит их число:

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
        ->appendSourcesParametersToMap(['id' => 7])
;

echo count($binder->getSourcesParametersToMap());
```

Код выведет `2`.

## Смотрите также

- [Binder::setSourcesParametersToMap](set-sources-parameters-to-map.md)
- [Binder::appendSourcesParametersToMap](append-sources-parameters-to-map.md)
