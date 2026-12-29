---
title: Построить адрес страницы CIBlock::ReplaceDetailUrl
description: 'Метод CIBlock::ReplaceDetailUrl подставляет значения в шаблон адреса. Три режима по параметру arrType, кодирование кодов, схлопывание слешей и подстановка домена.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Метод `CIBlock::ReplaceDetailUrl` подставляет значения элемента и инфоблока в шаблон адреса страницы. Тот же метод строит адрес раздела, если передать режим раздела.

Сигнатура метода в классе `CIBlock`:

```php
public static function ReplaceDetailUrl($url, $arr, $server_name = false, $arrType = false)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| url\* | `string` | Задает шаблон адреса с метками вида `#ID#` |
| arr\* | `array` | Задает значения для меток. Состав ключей зависит от режима |
| server_name | `bool` | Подставляет домен и каталог сайта в метки `#SERVER_NAME#` и `#SITE_DIR#`. По умолчанию — `false` |
| arrType | `string`, `bool` | Задает режим — `E` для элемента, `S` для раздела. По умолчанию — `false` |

## Метки и режимы {#modes}

Метки `#ID#` и `#CODE#` метод подставляет из ключей `ID` и `CODE` в любом режиме. Остальные метки зависят от режима.

| Метка | Режим `E` | Режим `S` | Без режима |
| --- | --- | --- | --- |
| `#ID#` | Ключ `ID` | Ключ `ID` | Ключ `ID` |
| `#CODE#` | Ключ `CODE` | Ключ `CODE` | Ключ `CODE` |
| `#ELEMENT_ID#` | Ключ `ID` | Пусто | Ключ `ELEMENT_ID` |
| `#ELEMENT_CODE#` | Ключ `CODE` | Пусто | Ключ `ELEMENT_CODE` |
| `#SECTION_ID#` | Ключ `IBLOCK_SECTION_ID` | Ключ `ID` | Ключ `IBLOCK_SECTION_ID` |
| `#SECTION_CODE#` | Символьный код раздела из базы данных | Ключ `CODE` | Ключ `SECTION_CODE` |
| `#SECTION_CODE_PATH#` | Путь разделов из базы данных | Путь разделов из базы данных | Пусто |
| `#PRODUCT_URL#` | Адрес родительского товара | Не подставляется | Не подставляется |
| `#SITE_DIR#` | Ключ `LANG_DIR` | Ключ `LANG_DIR` | Ключ `LANG_DIR` |
| `#LANG#` | Только при `server_name` | Только при `server_name` | Только при `server_name` |
| `#SERVER_NAME#` | Только при `server_name` | Только при `server_name` | Только при `server_name` |

Метки `#EXTERNAL_ID#`, `#IBLOCK_TYPE_ID#`, `#IBLOCK_ID#`, `#IBLOCK_CODE#` и `#IBLOCK_EXTERNAL_ID#` метод подставляет из одноименных ключей во всех режимах.

Без параметра `arrType` метод читает ключи `ELEMENT_ID` и `ELEMENT_CODE`, а не `ID` и `CODE`. Шаблон с метками `#ELEMENT_ID#` и `#ELEMENT_CODE#` в этом режиме получит пустые значения, если этих ключей нет в массиве.

## Возвращаемое значение

Метод возвращает строку адреса. Метки, которых нет в таблице, остаются в адресе как есть.

## Особенности

-  Значения кодов метод кодирует функцией `rawurlencode`. Пробел в коде становится `%20`.

-  Повторные слеши метод схлопывает в один, кроме слешей после двоеточия. Поэтому пустая метка в середине адреса оставляет один слеш.

-  Метку `#SITE_DIR#` метод подставляет из ключа `LANG_DIR` и без параметра `server_name`. Шаблон `#SITE_DIR#news/#ID#/` с ключом `LANG_DIR` равным `/en/` дает `/en/news/7/`.

-  При `server_name` равном `true` метод дополнительно подставляет метки `#LANG#` из ключа `LANG_DIR` и `#SERVER_NAME#` из домена сайта. Метку `#SITE_DIR#` он в этом случае берет из настроек сайта: в административном разделе и вне запущенного ядра по ключу `LID`, иначе из константы `SITE_DIR`.

-  Без `server_name` метки `#LANG#` и `#SERVER_NAME#` остаются в адресе как есть.

-  Метка `#PRODUCT_URL#` работает только в режиме `E`. Адрес строится по товару-родителю и требует модуля каталога.

## Примеры

Пример строит адрес по шаблону с метками элемента в двух режимах.

```php
<?php
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$url = '/news/#ELEMENT_ID#-#ELEMENT_CODE#/';
$element = ['ID' => 7, 'CODE' => 'a b'];

echo CIBlock::ReplaceDetailUrl($url, $element), PHP_EOL;
echo CIBlock::ReplaceDetailUrl($url, $element, false, 'E'), PHP_EOL;
```

Код выведет:

```text
/news/-/
/news/7-a%20b/
```

## Смотрите также

- [Построить адрес раздела](replace-section-url.md)
- [Получить поля и настройки инфоблока](get-array-by-id.md)
