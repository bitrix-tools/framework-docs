---
title: Получить стили элемента StyleInliner::getStyle
description: Статический метод StyleInliner::getStyle разбирает атрибут style элемента и возвращает свойства CSS массивом.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `StyleInliner::getStyle` разбирает атрибут `style` элемента и возвращает свойства массивом.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\StyleInliner`:

```php
public static function getStyle(Element $node, $singleStyle = true)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| node\* | [Bitrix\Main\Web\DOM\Element](../element/index.md) | Задает элемент |
| singleStyle | `bool` | Задает формат результата. При `true` для свойства возвращается одно значение, последнее из атрибута. При `false` — массив всех значений. По умолчанию — `true` |

Тип `singleStyle` в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает массив, где ключ — имя свойства, а значение — строка или массив строк. Если атрибута `style` нет или он пустой, метод возвращает пустой массив.

## Особенности

- Имена свойств метод не приводит к нижнему регистру. `color` и `COLOR` будут разными ключами.
- Объявления без двоеточия, с пробелом перед двоеточием, например `color : red`, и с символами кроме латиницы, цифр, `-` и `*` в имени, например `_height`, метод пропускает. Так же разбираются правила из тегов `<style>`.
- Точку с запятой внутри `data:` URL с `;base64` метод не считает разделителем.

## Примеры

**Пример.** Код читает стили абзаца:

```php
<?php
use Bitrix\Main\Web\DOM\Document;
use Bitrix\Main\Web\DOM\StyleInliner;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$document->loadHTML('<p style="color: red; margin: 0; margin: 0 auto">Текст</p>');
$paragraph = $document->getElementsByTagName('p')[0];

print_r(StyleInliner::getStyle($paragraph));
print_r(StyleInliner::getStyle($paragraph, false));
```

Код выведет:

```text
Array
(
    [color] => red
    [margin] => 0 auto
)
Array
(
    [color] => Array
        (
            [0] => red
        )

    [margin] => Array
        (
            [0] => 0
            [1] => 0 auto
        )

)
```

## Смотрите также

- [StyleInliner::setStyle](set-style.md)
