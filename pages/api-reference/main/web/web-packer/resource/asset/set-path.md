---
title: Задать путь к файлу ресурса Asset::setPath
description: Метод Asset::setPath проверяет файл и расширение пути, записывает путь в ресурс и возвращает текущий объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Asset::setPath` записывает в ресурс путь к файлу. Перед записью он проверяет, что файл есть, а расширение подходит типу ресурса.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Resource\Asset`:

```php
public function setPath($path)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| path\* | `string` | Путь к файлу от корня сайта |

## Возвращаемое значение

Текущий объект ресурса — для цепочки вызовов.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\ArgumentException` | Файла по пути нет |
| `\Bitrix\Main\ArgumentException` | Расширение пути не совпадает с типом ресурса |

## Особенности

- Проверка файла идет через [isExists](is-exists.md), а проверка расширения — через [detectType](detect-type.md).
- Путь записывается только после обеих проверок: при ошибке прежний путь остается.
- Путь сохраняется как есть, без нормализации.
- У [LangAsset](../lang-asset/index.md) проверка файла всегда успешна: языковой ресурс считает, что файл есть, и отвергает путь только по расширению.

## Примеры

**Пример.** Код задает верный путь и пробует два неверных:

```php
<?php
use Bitrix\Main\ArgumentException;
use Bitrix\Main\Web\WebPacker\Resource\JsAsset;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$asset = new JsAsset();

var_dump($asset->setPath('/bitrix/js/main/core/core.js') === $asset);
echo $asset->getPath() . PHP_EOL;

try
{
    (new JsAsset())->setPath('/bitrix/js/main/colorpicker/css/colorpicker.css');
}
catch (ArgumentException $e)
{
    echo $e->getMessage() . PHP_EOL;
}

try
{
    (new JsAsset())->setPath('/bitrix/js/main/core/nope.js');
}
catch (ArgumentException $e)
{
    echo $e->getMessage() . PHP_EOL;
}
```

Код выведет:

```text
bool(true)
/bitrix/js/main/core/core.js
Path has wrong ext of `/bitrix/js/main/colorpicker/css/colorpicker.css` for Asset with type `js`.
Can not locate file by path `/bitrix/js/main/core/nope.js`.
```

## Смотрите также

- [Asset::getPath](get-path.md)
- [Asset::isExists](is-exists.md)
- [Asset::detectType](detect-type.md)
