---
title: Получить адрес ресурса Asset::getUri
description: Метод Asset::getUri возвращает заданный адрес или собирает его из адреса сайта, пути и параметров файла.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Asset::getUri` возвращает адрес ресурса для браузера.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Resource\Asset`:

```php
public function getUri()
```

## Возвращаемое значение

| Значение | Когда |
| --- | --- |
| `string` | Адрес задали методом [setUri](set-uri.md). Возвращается как есть |
| `string` | Ресурс создан с путем к файлу. Адрес собирается из адреса сайта, пути и параметров файла |
| `null` | Ни адреса, ни пути у ресурса нет |

Собранный адрес выглядит так: `https://example.ru/bitrix/js/main/colorpicker/css/colorpicker.css?1797588465.4701`. Параметр — время изменения и размер файла, записанные через точку. Например: `https://example.ru/bitrix/js/main/colorpicker/css/colorpicker.css?1797588465.4701`.

## Особенности

- Адрес сайта берет [Builder::getDefaultSiteUri](../../builder/get-default-site-uri.md).
- Время изменения и размер метод читает у файла при каждом вызове и не кеширует. Поэтому адрес меняется после правки файла.
- Заданный адрес перекрывает путь: пока он есть, метод не обращается к файлу.
- Метод не проверяет, что по адресу что-то отдается.
- Адрес используют [Package::toArray](../package/to-array.md) и сборка: у ресурса с путем он попадает в `path` записи.

## Примеры

**Пример.** Код выводит адрес ресурса из файла, заданный адрес и адрес ресурса без пути:

```php
<?php
use Bitrix\Main\Web\WebPacker\Resource\Asset;
use Bitrix\Main\Web\WebPacker\Resource\JsAsset;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$css = Asset::create('/bitrix/js/main/colorpicker/css/colorpicker.css');
$uri = $css->getUri();

echo parse_url($uri, PHP_URL_PATH) . PHP_EOL;
var_dump(parse_url($uri, PHP_URL_QUERY) !== null);

echo (new JsAsset())->setUri('https://example.ru/demo.js')->getUri() . PHP_EOL;
var_dump((new JsAsset())->getUri());
```

Код выведет:

```text
/bitrix/js/main/colorpicker/css/colorpicker.css
bool(true)
https://example.ru/demo.js
NULL
```

## Смотрите также

- [Asset::setUri](set-uri.md)
- [Builder::getDefaultSiteUri](../../builder/get-default-site-uri.md)
