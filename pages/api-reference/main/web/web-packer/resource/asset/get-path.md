---
title: Получить путь к файлу ресурса Asset::getPath
description: Метод Asset::getPath возвращает путь к файлу ресурса или null, если ресурс создан без пути.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Asset::getPath` возвращает путь к файлу ресурса — тот, что задали в конструкторе или методом [setPath](set-path.md).

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Resource\Asset`:

```php
public function getPath()
```

## Возвращаемое значение

| Значение | Когда |
| --- | --- |
| `string` | Путь задан. Возвращается в том виде, в каком его передали: без приведения к абсолютному пути |
| `null` | Ресурс создан без пути, например с содержимым |

## Особенности

- Путь относительный: он считается от корня сайта, а не от файловой системы.
- Метод не проверяет, что файл на месте. Проверка есть в [setPath](set-path.md) и [isExists](is-exists.md).
- Адрес для браузера метод не возвращает — его собирает [getUri](get-uri.md).

## Примеры

**Пример.** Код выводит путь у ресурса из файла и у ресурса с содержимым:

```php
<?php
use Bitrix\Main\Web\WebPacker\Resource\Asset;
use Bitrix\Main\Web\WebPacker\Resource\JsAsset;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo Asset::create('/bitrix/js/main/core/core.js')->getPath() . PHP_EOL;
var_dump((new JsAsset())->setContent("console.log('demo');")->getPath());
```

Код выведет:

```text
/bitrix/js/main/core/core.js
NULL
```

## Смотрите также

- [Asset::setPath](set-path.md)
- [Asset::getUri](get-uri.md)
