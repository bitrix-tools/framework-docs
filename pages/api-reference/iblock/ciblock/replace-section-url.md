---
title: Построить адрес раздела CIBlock::ReplaceSectionUrl
description: 'Метод CIBlock::ReplaceSectionUrl подставляет значения раздела в шаблон адреса. Переименование меток и режим раздела в параметре arrType.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Метод `CIBlock::ReplaceSectionUrl` подставляет значения раздела в шаблон адреса страницы. Метод переименовывает метки `#ID#` и `#CODE#` в метки раздела и вызывает [ReplaceDetailUrl](replace-detail-url.md).

Сигнатура метода в классе `CIBlock`:

```php
public static function ReplaceSectionUrl($url, $arr, $server_name = false, $arrType = false)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| url\* | `string` | Задает шаблон адреса с метками вида `#ID#` или `#SECTION_ID#` |
| arr\* | `array` | Задает значения для меток. Состав ключей зависит от режима |
| server_name | `bool` | Подставляет домен и каталог сайта. По умолчанию — `false` |
| arrType | `string`, `bool` | Задает режим. Для адреса раздела передавайте `S` |

## Возвращаемое значение

Метод возвращает строку адреса. Метки, которых нет в шаблоне подстановки, остаются в адресе как есть.

## Особенности

-  Перед подстановкой метод заменяет метку `#ID#` на `#SECTION_ID#`, а метку `#CODE#` на `#SECTION_CODE#`.

-  В режиме `S` метка `#SECTION_ID#` получает ключ `ID`, а метка `#SECTION_CODE#` получает ключ `CODE`. Метки `#ELEMENT_ID#` и `#ELEMENT_CODE#` остаются пустыми.

-  Без параметра `arrType` метка `#SECTION_ID#` получает ключ `IBLOCK_SECTION_ID`, а метка `#SECTION_CODE#` — ключ `SECTION_CODE`. Поэтому адрес по шаблону `/news/#ID#/#CODE#/` без режима дает `/news/`.

-  Ключи `ID` и `CODE` раздела метод читает только в режиме `S`. Без режима для меток раздела нужны ключи `IBLOCK_SECTION_ID` и `SECTION_CODE`.

-  Символьный код метод кодирует функцией `rawurlencode`, а повторные слеши схлопывает в один.

## Примеры

Пример строит адрес раздела по шаблону в двух режимах.

```php
<?php
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$url = '/news/#ID#/#CODE#/';
$section = ['ID' => 5, 'CODE' => 'about'];

echo CIBlock::ReplaceSectionUrl($url, $section), PHP_EOL;
echo CIBlock::ReplaceSectionUrl($url, $section, false, 'S'), PHP_EOL;
```

Код выведет:

```text
/news/
/news/5/about/
```

## Смотрите также

- [Построить адрес страницы](replace-detail-url.md)
- [Получить поля и настройки инфоблока](get-array-by-id.md)
