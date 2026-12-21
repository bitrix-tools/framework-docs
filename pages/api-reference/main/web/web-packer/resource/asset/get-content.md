---
title: Получить содержимое ресурса Asset::getContent
description: Метод Asset::getContent возвращает заданное содержимое или читает файл ресурса, а при наличии минифицированной версии — ее.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Asset::getContent` возвращает содержимое ресурса: заданное методом [setContent](set-content.md) или прочитанное из файла.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Resource\Asset`:

```php
public function getContent()
```

## Возвращаемое значение

| Значение | Когда |
| --- | --- |
| `string` | Содержимое задали методом [setContent](set-content.md) |
| `string` | Файл по пути прочитан |
| `null` | Содержимое не задавали, а файла по пути нет |

## Особенности

- Если рядом с файлом лежит версия `.min`, метод читает ее: расширение ищется по последней точке, поэтому для `colorpicker.css` это `colorpicker.min.css`.
- В минифицированном файле метод заменяет последнюю строку: относительную ссылку `//# sourceMappingURL=…` он дополняет адресом сайта из [Builder::getDefaultSiteUri](../../builder/get-default-site-uri.md). Если такой строки нет, содержимое возвращается без правок.
- Пустая строка в [setContent](set-content.md) считается незаданным содержимым: метод переходит к файлу.
- Файл читается при каждом вызове: содержимое не кешируется.
- Размер файла метод не ограничивает: содержимое скриптов ядра занимает сотни килобайт.

## Примеры

**Пример.** Код проверяет, что прочитана минифицированная версия стилей, что ссылка на карту в скрипте стала абсолютной и что пустое содержимое файлом не считается:

```php
<?php
use Bitrix\Main\Web\WebPacker\Builder;
use Bitrix\Main\Web\WebPacker\Resource\Asset;
use Bitrix\Main\Web\WebPacker\Resource\JsAsset;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$css = Asset::create('/bitrix/js/main/colorpicker/css/colorpicker.css');
$content = $css->getContent();

var_dump(is_string($content) && $content !== '');
var_dump($content === file_get_contents($_SERVER['DOCUMENT_ROOT'] . '/bitrix/js/main/colorpicker/css/colorpicker.min.css'));

$core = Asset::create('/bitrix/js/main/core/core.js');
var_dump(str_contains($core->getContent(), '//# sourceMappingURL=' . Builder::getDefaultSiteUri()));

var_dump((new JsAsset())->setContent('')->getContent());
```

Код выведет:

```text
bool(true)
bool(true)
bool(true)
NULL
```

## Смотрите также

- [Asset::setContent](set-content.md)
- [Asset::getUri](get-uri.md)
- [Builder::getDefaultSiteUri](../../builder/get-default-site-uri.md)
