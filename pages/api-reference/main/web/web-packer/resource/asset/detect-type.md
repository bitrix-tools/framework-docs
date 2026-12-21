---
title: Определить тип ресурса Asset::detectType
description: Статический метод Asset::detectType определяет тип ресурса по расширению пути без учета регистра.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `Asset::detectType` определяет тип ресурса по расширению файла.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Resource\Asset`:

```php
public static function detectType($path)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| path\* | `string` | Путь к файлу или его имя |

## Возвращаемое значение

| Расширение | Значение |
| --- | --- |
| `js` | `js` |
| `css` | `css` |
| `htm`, `html` | `layout` |
| `php` | `lang` |
| другое или расширения нет | `null` |

## Особенности

- Регистр расширения не важен: путь `demo.HTML` дает `layout`.
- Метод смотрит только последнюю точку в пути: `demo.min.js` дает `js`.
- Файл по пути не проверяется: метод работает с одной строкой.
- Метод вызывают [create](create.md) и [setPath](set-path.md): первый выбирает класс ресурса, второй сверяет расширение с типом.

## Примеры

**Пример.** Код определяет тип для разных расширений:

```php
<?php
use Bitrix\Main\Web\WebPacker\Resource\Asset;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$names = ['demo.js', 'demo.CSS', 'demo.html', 'demo.htm', 'demo.php', 'demo.txt', 'demo'];

foreach ($names as $name)
{
    echo $name . ' ' . var_export(Asset::detectType('/local/' . $name), true) . PHP_EOL;
}
```

Код выведет:

```text
demo.js 'js'
demo.CSS 'css'
demo.html 'layout'
demo.htm 'layout'
demo.php 'lang'
demo.txt NULL
demo NULL
```

## Смотрите также

- [Asset::create](create.md)
- [Asset::setPath](set-path.md)
