---
title: Создать ресурс по пути Asset::create
description: Статический метод Asset::create создает ресурс нужного типа по расширению пути к файлу.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `Asset::create` создает ресурс по пути к файлу: тип ресурса он определяет по расширению.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Resource\Asset`:

```php
public static function create($path)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| path\* | `string` | Путь к файлу от корня сайта, например `/bitrix/js/main/core/core.js` |

## Возвращаемое значение

Объект-наследник `Asset` по типу файла:

| Тип | Класс |
| --- | --- |
| `js` | `JsAsset` |
| `css` | `CssAsset` |
| `layout` | `LayoutAsset` |
| `lang` | [LangAsset](../lang-asset/index.md) |

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\ArgumentException` | Тип файла определить не удалось: расширение неизвестно или его нет |

## Особенности

- Файл по пути не читается: метод только выбирает класс.
- Для языкового файла наличие файла не проверяется: [LangAsset](../lang-asset/index.md) считает, что ресурс есть всегда.
- Для остальных типов конструктор наследника вызывает [setPath](set-path.md), и тот проверяет файл. Ошибка отсутствующего файла приходит оттуда.
- Путь к файлу можно не указывать: ресурс с содержимым создают конструктором наследника и методом [setContent](set-content.md).

## Примеры

**Пример.** Код создает три ресурса по путям и пробует создать ресурс с неизвестным расширением:

```php
<?php
use Bitrix\Main\ArgumentException;
use Bitrix\Main\Web\WebPacker\Resource\Asset;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$paths = [
    '/bitrix/js/main/core/core.js',
    '/bitrix/js/main/colorpicker/css/colorpicker.css',
    '/bitrix/modules/main/classes/general/time.php',
];

foreach ($paths as $path)
{
    $asset = Asset::create($path);
    echo $asset->getType() . ' ' . get_class($asset) . PHP_EOL;
}

try
{
    Asset::create('/local/demo.txt');
}
catch (ArgumentException $e)
{
    echo $e->getMessage() . PHP_EOL;
}
```

Код выведет:

```text
js Bitrix\Main\Web\WebPacker\Resource\JsAsset
css Bitrix\Main\Web\WebPacker\Resource\CssAsset
lang Bitrix\Main\Web\WebPacker\Resource\LangAsset
Unknown type ``.
```

## Смотрите также

- [Asset::detectType](detect-type.md)
- [Asset::setPath](set-path.md)
- [LangAsset — языковой ресурс пакета](../lang-asset/index.md)
