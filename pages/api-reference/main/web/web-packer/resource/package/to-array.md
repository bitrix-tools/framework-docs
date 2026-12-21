---
title: Получить ресурсы массивом Package::toArray
description: Метод Package::toArray возвращает записи о ресурсах пакета с типом, адресом, содержимым и признаком кеша. Набор записей зависит от режима загрузки по адресу.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Package::toArray` превращает ресурсы пакета в массив записей для сборки. Режим загрузки по адресу меняет то, какие ресурсы попадут в массив.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Resource\Package`:

```php
public function toArray($type = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| type | `string`<br>`null` | Тип ресурса: `css`, `lang`, `layout` или `js`. По умолчанию — `null`: метод обрабатывает все ресурсы пакета |

## Возвращаемое значение

Массив записей. Каждая запись — ассоциативный массив с полями:

#|
|| Поле | Тип | Описание ||
|| type | `string` | Тип ресурса ||
|| path | `string`<br>`null` | Адрес ресурса. У ресурса с явно заданным адресом — он сам, у ресурса с файлом — адрес, собранный из адреса сайта, пути, времени изменения и размера файла. У ресурса только с содержимым — `null` ||
|| content | `string`<br>`array`<br>`null` | Содержимое ресурса. Для языковых фраз — массив фраз ||
|| cache | `bool` | Признак кеширования. Всегда `true` ||
|#

Какие ресурсы попадают в массив:

| Режим | Ресурс с содержимым без файла | Ресурс с файлом |
| --- | --- | --- |
| Обычный | Попадает, поле `path` — `null` | Попадает, если файл не пуст |
| После [onDemand](on-demand.md) | Пропускается | Попадает, поле `content` — содержимое файла или значение, заданное явно |

## Особенности

- Фильтр по типу здесь нестрогий, в отличие от [getAssets](get-assets.md): тип сравнивается оператором `!=`.
- Признак `cache` метод всегда записывает как `true` и не смотрит на настройки ресурса.
- Адрес ресурса с файлом метод не кеширует: метод [Asset::getUri](../asset/get-uri.md) собирает его при каждом вызове.
- Содержимое ресурса с файлом читается с диска. Если рядом лежит минифицированная версия файла, читается она.

## Примеры

**Пример.** Код выводит число записей до и после включения режима загрузки по адресу и путь оставшегося ресурса:

```php
<?php
use Bitrix\Main\Web\WebPacker\Resource\Asset;
use Bitrix\Main\Web\WebPacker\Resource\JsAsset;
use Bitrix\Main\Web\WebPacker\Resource\Package;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$package = (new Package())
    ->addAsset((new JsAsset())->setContent("console.log('demo');"))
    ->addAsset(Asset::create('/bitrix/js/main/colorpicker/css/colorpicker.css'));

echo count($package->toArray()) . PHP_EOL;

$package->onDemand();

echo count($package->toArray()) . PHP_EOL;

foreach ($package->toArray() as $item)
{
    echo $item['type'] . ' ' . parse_url($item['path'], PHP_URL_PATH) . PHP_EOL;
}
```

Код выведет:

```text
2
1
css /bitrix/js/main/colorpicker/css/colorpicker.css
```

После `onDemand` скрипт остался без адреса и в массив не попал. В записи адрес полный — с адресом сайта и параметрами из времени изменения и размера файла; в примере выведен только путь, чтобы вывод не зависел от установки.

## Смотрите также

- [Package::getAssets](get-assets.md)
- [Package::onDemand](on-demand.md)
