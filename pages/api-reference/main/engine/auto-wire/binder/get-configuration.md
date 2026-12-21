---
title: Получить настройки Binder::getConfiguration
description: Метод Binder::getConfiguration возвращает массив настроек объекта Binder. В ключе sourceParameters массив хранит источники параметров.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Binder::getConfiguration` возвращает массив настроек объекта. Настройки передают в методы [buildForFunction](build-for-function.md), [buildForMethod](build-for-method.md) или [setConfiguration](set-configuration.md).

Сигнатура метода в классе `Bitrix\Main\Engine\AutoWire\Binder`:

```php
public function getConfiguration()
```

## Возвращаемое значение

Метод возвращает массив настроек. Объект `Binder` читает из него только ключ `sourceParameters` — источники параметров. Этот ключ меняют и методы [setSourcesParametersToMap](set-sources-parameters-to-map.md) и [appendSourcesParametersToMap](append-sources-parameters-to-map.md). Другие ключи объект хранит, но не использует их.

## Примеры

**Пример.** Код задает настройки при создании объекта, добавляет источник и выводит ключи настроек:

```php
<?php
use Bitrix\Main\Engine\AutoWire\Binder;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$binder =
    Binder::buildForFunction(
        static function (int $id): int
        {
            return $id;
        },
        ['scope' => 'demo']
    )
        ->appendSourcesParametersToMap(['id' => 5])
;

echo implode(', ', array_keys($binder->getConfiguration()));
```

Код выведет `scope, sourceParameters`.

## Смотрите также

- [Binder::setConfiguration](set-configuration.md)
- [Binder::getSourcesParametersToMap](get-sources-parameters-to-map.md)
