---
title: Задать пакет ресурсов Module::setPackage
description: Метод Module::setPackage задает модулю пакет ресурсов и возвращает модуль для цепочки вызовов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Module::setPackage` задает модулю пакет ресурсов [Package](../resource/package/index.md).

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Module`:

```php
public function setPackage(Resource\Package $package)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| package\* | `Bitrix\Main\Web\WebPacker\Resource\Package` | Пакет ресурсов модуля |

## Возвращаемое значение

Текущий модуль. Это позволяет собрать модуль цепочкой вызовов.

## Особенности

- Метод заменяет прежний пакет целиком. Прежний пакет модуль больше не хранит.
- Тип параметра проверяет сигнатура метода: другой объект вызовет ошибку `\TypeError`.

## Примеры

**Пример.** Код задает модулю пакет и выводит число ресурсов в нем:

```php
<?php
use Bitrix\Main\Web\WebPacker\Module;
use Bitrix\Main\Web\WebPacker\Resource\JsAsset;
use Bitrix\Main\Web\WebPacker\Resource\Package;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$package = (new Package())
    ->addAsset((new JsAsset())->setContent("console.log('demo');"));

$module = (new Module('demo.module'))->setPackage($package);

echo count($module->getPackage()->getAssets()) . PHP_EOL;
```

Код выведет:

```text
1
```

## Смотрите также

- [Module::getPackage](get-package.md)
- [Package — набор ресурсов модуля](../resource/package/index.md)
