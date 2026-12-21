---
title: Получить ресурсы пакета Package::getAssets
description: Метод Package::getAssets возвращает все ресурсы пакета в порядке добавления или только ресурсы заданного типа.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Package::getAssets` возвращает ресурсы пакета: все или только одного типа.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Resource\Package`:

```php
public function getAssets($type = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| type | `string`<br>`null` | Тип ресурса: `css`, `lang`, `layout` или `js`. По умолчанию — `null`: метод возвращает все ресурсы |

## Возвращаемое значение

Массив объектов `Bitrix\Main\Web\WebPacker\Resource\Asset`. Без типа метод отдает внутренний список пакета в порядке добавления. С типом — новый массив только из подходящих ресурсов.

## Особенности

- Тип сравнивается строго, оператором `!==`. Значение `'0'` или пустая строка равнозначны отсутствию параметра: метод вернет все ресурсы.
- Ресурсы отдаются объектами, а не копиями: изменения объекта через `setContent` или `setUri` видны в пакете.
- Метод не фильтрует ресурсы по наличию содержимого или адреса — это делает [toArray](to-array.md).

## Примеры

**Пример.** Код выводит число ресурсов в пакете и список стилей:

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

foreach ($package->getAssets('css') as $asset)
{
    echo $asset->getType() . ' ' . $asset->getName() . PHP_EOL;
}
```

Код выведет:

```text
2
css colorpicker.css
```

## Смотрите также

- [Package::addAsset](add-asset.md)
- [Package::toArray](to-array.md)
