---
title: Перенести стили в документе StyleInliner::inlineDocument
description: Статический метод StyleInliner::inlineDocument переносит правила CSS из тегов style или из массива в атрибуты style элементов объекта Document.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `StyleInliner::inlineDocument` переносит правила CSS в атрибуты `style` элементов документа. Метод меняет переданный объект [Document](../document/index.md). Используйте метод, если документ нужно еще обработать до сборки HTML.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\StyleInliner`:

```php
public static function inlineDocument(Document $document, ?array $styleList = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| document\* | `Bitrix\Main\Web\DOM\Document` | Задает документ |
| styleList | `array` или `null` | Задает правила вместо тегов `<style>`. По умолчанию — `null` |

Каждое правило в `styleList` — массив с двумя ключами:

- `SELECTOR` — селектор CSS, например `'p'` или `'.note'`,
- `STYLE` — массив свойств, например `['color' => 'red', 'margin' => '0']`. Значения должны быть строками, массив вызовет `\TypeError`.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Если `styleList` равен `null` или пустому массиву, метод читает теги `<style>` из `<head>`, кроме тегов с `media="print"`. Правила метод сортирует по точности селектора, поэтому точное правило побеждает общее.
- Правила из `styleList` метод не сортирует. Если два правила задают одно свойство, побеждает правило, которое стоит в массиве раньше. Исключение — значения с `!important`, из них побеждает последнее.
- Селектор в `styleList` должен быть один. Список через запятую, например `'p, li'`, ничего не найдет. Ограничения селекторов описаны на странице [StyleInliner](index.md#как-переносятся-стили).
- Метод записывает стили через [setStyle](set-style.md) в режиме добавления. Свойства из атрибута `style` элемента сохраняются. Их заменяет только значение, которое заканчивается на `!important` в любом регистре.

## Примеры

**Пример.** Код задает правила массивом и переносит их в документ:

```php
<?php
use Bitrix\Main\Web\DOM\Document;
use Bitrix\Main\Web\DOM\StyleInliner;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$document->loadHTML('<p class="price" style="color: red">100 ₽</p><p>Описание</p>');

StyleInliner::inlineDocument($document, [
    ['SELECTOR' => 'p', 'STYLE' => ['color' => 'black', 'margin' => '0']],
    ['SELECTOR' => '.price', 'STYLE' => ['font-weight' => 'bold']],
]);

echo $document->saveHTML();
```

Код выведет `<p class="price" style="color: red;margin: 0;font-weight: bold;">100 ₽</p><p style="color: black;margin: 0;">Описание</p>`. Цвет первого абзаца остался из атрибута `style`.

## Смотрите также

- [StyleInliner::inlineHtml](inline-html.md)
- [StyleInliner::setStyle](set-style.md)
- [Document](../document/index.md)
