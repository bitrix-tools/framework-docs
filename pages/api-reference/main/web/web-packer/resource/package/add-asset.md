---
title: Добавить ресурс в пакет Package::addAsset
description: Метод Package::addAsset добавляет ресурс в конец пакета и возвращает пакет для цепочки вызовов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Package::addAsset` добавляет ресурс в конец пакета.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Resource\Package`:

```php
public function addAsset(Asset $item)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| item\* | [Bitrix\Main\Web\WebPacker\Resource\Asset](../asset/index.md) | Ресурс: `JsAsset`, `CssAsset`, [LangAsset](../lang-asset/index.md) или `LayoutAsset`. Другой объект метод не примет |

## Возвращаемое значение

Текущий пакет. Это позволяет собрать пакет цепочкой вызовов.

## Особенности

- Метод только дописывает ресурс в конец списка. Повторное добавление того же объекта создает вторую запись — проверок на дубликат нет.
- Порядок добавления сохраняется: его возвращает [getAssets](get-assets.md) без типа и использует [toArray](to-array.md).
- Тип ресурса метод не проверяет — его задает сам ресурс.

## Примеры

**Пример.** Код добавляет в пакет ресурс с содержимым и ресурс с файлом и выводит число всех ресурсов и число стилей:

```php
<?php
use Bitrix\Main\Web\WebPacker\Resource\Asset;
use Bitrix\Main\Web\WebPacker\Resource\JsAsset;
use Bitrix\Main\Web\WebPacker\Resource\Package;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$package = (new Package())
    ->addAsset((new JsAsset())->setContent("console.log('demo');"))
    ->addAsset(Asset::create('/bitrix/js/main/colorpicker/css/colorpicker.css'));

echo count($package->getAssets()) . PHP_EOL;
echo count($package->getAssets('css')) . PHP_EOL;
```

Код выведет:

```text
2
1
```

## Смотрите также

- [Package::getAssets](get-assets.md)
- [Package::isOnDemand](is-on-demand.md)
