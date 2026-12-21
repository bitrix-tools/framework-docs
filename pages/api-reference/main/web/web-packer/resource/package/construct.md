---
title: Создать пакет ресурсов Package::__construct
description: Метод Package::__construct создает пакет и добавляет в него готовый список ресурсов в переданном порядке.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `Package::__construct` создает пакет ресурсов. Список ресурсов можно передать сразу в конструкторе или добавить позже методом [addAsset](add-asset.md).

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Resource\Package`:

```php
public function __construct(array $assets = [])
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| assets | `array` | Список ресурсов — объектов, унаследованных от `Bitrix\Main\Web\WebPacker\Resource\Asset`. Каждый ресурс конструктор добавляет методом [addAsset](add-asset.md). По умолчанию — `[]` |

## Особенности

- Тип элементов массива конструктор не проверяет. Чужой объект попадет в список, а ошибка возникнет позже — при [getAssets](get-assets.md), [toArray](to-array.md) или сборке пакета.
- Ресурсы сохраняют порядок из переданного массива.
- Пакет без параметров создает пустой список.

## Примеры

**Пример.** Код создает пакет из ресурса с содержимым и ресурса с файлом и выводит их типы и имена:

```php
<?php
use Bitrix\Main\Web\WebPacker\Resource\Asset;
use Bitrix\Main\Web\WebPacker\Resource\JsAsset;
use Bitrix\Main\Web\WebPacker\Resource\Package;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$package = new Package([
    (new JsAsset())->setContent("console.log('demo');"),
    Asset::create('/bitrix/js/main/core/core.js'),
]);

foreach ($package->getAssets() as $asset)
{
    echo $asset->getType() . ' ' . ($asset->getName() ?? 'без файла') . PHP_EOL;
}
```

Код выведет:

```text
js без файла
js core.js
```

Первый ресурс получил содержимое и остался без файла, второй создан по пути к файлу ядра.

## Смотрите также

- [Package::addAsset](add-asset.md)
- [Package::getAssets](get-assets.md)
