---
title: Перенести стили в строке HTML StyleInliner::inlineHtml
description: Статический метод StyleInliner::inlineHtml разбирает строку HTML, переносит правила CSS в атрибуты style элементов и возвращает новую строку HTML.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `StyleInliner::inlineHtml` переносит правила CSS в атрибуты `style` элементов. Метод создает [Document](../document/index.md), разбирает строку методом `loadHTML`, вызывает [inlineDocument](inline-document.md) и собирает HTML методом `saveHTML`.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\StyleInliner`:

```php
public static function inlineHtml($html, ?array $styleList = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| html\* | `string` | Задает HTML письма или страницы |
| styleList | `array` или `null` | Задает правила вместо тегов `<style>`. Формат описан на странице [inlineDocument](inline-document.md). По умолчанию — `null`, метод берет правила из `<head>` |

Тип `html` в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает строку HTML с атрибутами `style`.

## Особенности

- Правила из `<style>` метод находит, только если в HTML есть `<html>` и `<head>`. Для фрагмента без них передайте правила в `styleList`.
- HTML собирается заново парсером ядра, поэтому меняется и разметка вне стилей. Объявление `<!DOCTYPE>` пропадает, пустые элементы могут стать одиночными тегами, текст экранируется. Подробнее — на странице [Document::saveHTML](../document/save-html.md).
- Из блока `@media` метод отбрасывает только первое правило. Следующие правила блока переносятся в атрибуты как обычные, без учета условия `@media`.
- Директивы `@import` и `@charset` метод не удаляет. Правило сразу после них теряется, даже если директива стоит в другом теге `<style>`. Уберите такие директивы из CSS перед вызовом.

## Примеры

**Пример.** Код переносит стили письма в атрибуты:

```php
<?php
use Bitrix\Main\Web\DOM\StyleInliner;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$html = '<html><head><style>p { color: black; font-size: 14px; } #main .note { color: green; }</style></head>'
    . '<body><div id="main"><p class="note" style="font-size: 16px">Важно</p><p>Текст</p></div></body></html>';

echo StyleInliner::inlineHtml($html);
```

Код выведет одной строкой:

```html
<html><head><style>p { color: black; font-size: 14px; } #main .note { color: green; }</style></head><body><div id="main"><p class="note" style="font-size: 16px;color: green;">Важно</p><p style="color: black;font-size: 14px;">Текст</p></div></body></html>
```

У первого абзаца размер шрифта остался из атрибута `style`, а цвет взят из более точного правила `#main .note`.

## Смотрите также

- [StyleInliner::inlineDocument](inline-document.md)
- [Document::saveHTML](../document/save-html.md)
