---
title: Записать стили элемента StyleInliner::setStyle
description: Статический метод StyleInliner::setStyle записывает свойства CSS в атрибут style элемента — целиком или с добавлением к текущим.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `StyleInliner::setStyle` записывает свойства в атрибут `style` элемента. Метод может заменить атрибут целиком или добавить свойства к текущим.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\StyleInliner`:

```php
public static function setStyle(Element $node, $styleList, $append = false)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| node\* | [Bitrix\Main\Web\DOM\Element](../element/index.md) | Задает элемент |
| styleList\* | `array` | Задает свойства, например `['color' => 'red']`. В режиме замены значение может быть массивом, тогда свойство повторится в атрибуте для каждого значения. В режиме добавления значения должны быть строками, массив вызовет `\TypeError` |
| append | `bool` | Задает режим записи. При `false` метод заменяет атрибут `style` целиком, при `true` добавляет свойства к текущим. По умолчанию — `false` |

Типы `styleList` и `append` в таблице описывают назначение аргументов. Сигнатура PHP их не объявляет.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- В режиме добавления метод не заменяет свойство, которое уже есть в атрибуте. Старое значение заменяет только значение, которое заканчивается на `!important` в любом регистре.
- В режиме добавления метод читает атрибут через [getStyle](get-style.md). Повторы свойства сокращаются до последнего значения, например `margin: 0; margin: 0 auto` станет `margin: 0 auto;`.
- В режиме добавления пустой `styleList` ничего не меняет. В режиме замены пустой массив оставит пустой атрибут `style=""`.
- Метод записывает свойства в формате `имя: значение;` без пробела между объявлениями.

## Примеры

**Пример.** Код добавляет свойства к стилям абзаца:

```php
<?php
use Bitrix\Main\Web\DOM\Document;
use Bitrix\Main\Web\DOM\StyleInliner;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$document->loadHTML('<p style="color: red">Текст</p>');
$paragraph = $document->getElementsByTagName('p')[0];

StyleInliner::setStyle($paragraph, ['color' => 'green', 'padding' => '4px'], true);
echo $document->saveHTML() . PHP_EOL;

StyleInliner::setStyle($paragraph, ['color' => 'blue !important'], true);
echo $document->saveHTML() . PHP_EOL;

StyleInliner::setStyle($paragraph, ['margin' => '0']);
echo $document->saveHTML();
```

Код выведет:

```text
<p style="color: red;padding: 4px;">Текст</p>
<p style="color: blue !important;padding: 4px;">Текст</p>
<p style="margin: 0;">Текст</p>
```

## Смотрите также

- [StyleInliner::getStyle](get-style.md)
- [StyleInliner::inlineDocument](inline-document.md)
