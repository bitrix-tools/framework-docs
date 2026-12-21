---
title: Asset — ресурс сборки WebPacker
description: Абстрактный класс Bitrix\Main\Web\WebPacker\Resource\Asset описывает ресурс пакета — скрипт, стили, верстку или языковой файл.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Web\WebPacker\Resource`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Asset` описывает один ресурс пакета: скрипт, стили, фрагмент верстки или языковой файл. Ресурсы складывают в [Package](../package/index.md), пакет передают модулю [Module](../../module/index.md), а модуль — сборке [Builder](../../builder/index.md).

Ресурс создают двумя способами: по пути к файлу методом [create](create.md) или с содержимым — `(new JsAsset())->setContent(…)`. Второй способ не читает файл и не зависит от установки.

Класс абстрактный. Наследники отличаются только типом: `JsAsset`, `CssAsset`, `LayoutAsset` и [LangAsset](../lang-asset/index.md).

## Конструктор

Конструктор `__construct($path = null)` вызывает [setPath](set-path.md), если путь не пустой. Поэтому путь можно передать сразу: `new LangAsset('/bitrix/modules/main/classes/general/time.php')`.

## Константы класса {#constants}

| Константа | Значение | Тип ресурса |
| --- | --- | --- |
| `JS` | `js` | Скрипт |
| `CSS` | `css` | Стили |
| `LAYOUT` | `layout` | Фрагмент верстки |
| `LANG` | `lang` | Языковой файл |

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [create](create.md) | Создает ресурс по пути к файлу | |
| [getTypeList](get-type-list.md) | Возвращает список типов ресурсов | |
| [detectType](detect-type.md) | Определяет тип ресурса по расширению пути | |
| [getType](get-type.md) | Возвращает тип ресурса | |
| [getPath](get-path.md) | Возвращает путь к файлу ресурса | |
| [setPath](set-path.md) | Задает путь к файлу ресурса | |
| [getUri](get-uri.md) | Возвращает адрес ресурса | |
| [setUri](set-uri.md) | Задает адрес ресурса | |
| [setContent](set-content.md) | Задает содержимое ресурса | |
| [getName](get-name.md) | Возвращает имя файла ресурса | |
| [getContent](get-content.md) | Возвращает содержимое ресурса | |
| [isExists](is-exists.md) | Проверяет, есть ли файл ресурса | |

## Примеры

**Пример.** Код создает ресурсы по путям и по содержимому и выводит их тип и имя файла:

```php
<?php
use Bitrix\Main\Web\WebPacker\Resource\Asset;
use Bitrix\Main\Web\WebPacker\Resource\JsAsset;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$css = Asset::create('/bitrix/js/main/colorpicker/css/colorpicker.css');
echo $css->getType() . ' ' . $css->getName() . PHP_EOL;

$inline = (new JsAsset())->setContent("console.log('demo');");
echo $inline->getType() . ' ' . var_export($inline->getName(), true) . PHP_EOL;
```

Код выведет:

```text
css colorpicker.css
js NULL
```

## Смотрите также

- [Package — набор ресурсов модуля](../package/index.md)
- [LangAsset — языковой ресурс пакета](../lang-asset/index.md)
- [Module — модуль JS-пакета WebPacker](../../module/index.md)
