---
title: Разобрать HTML в документ Document::loadHTML
description: Метод Document::loadHTML разбирает строку HTML парсером документа и добавляет полученные узлы в документ.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Document::loadHTML` разбирает строку HTML и добавляет узлы в конец документа. Разбор выполняет парсер документа, по умолчанию `HtmlParser`.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Document`:

```php
public function loadHTML($source)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| source\* | `string` | Задает HTML — целую страницу или фрагмент разметки |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод не очищает документ. Повторный вызов добавит новые узлы после уже загруженных.
- Парсер не исправляет разметку по правилам HTML5. Незакрытые теги, например `<li>1<li>2`, становятся вложенными друг в друга. Элементы `HTML`, `HEAD` и `BODY` парсер не добавляет, если их нет в исходной строке.
- Имена тегов парсер хранит в верхнем регистре, имена атрибутов — в нижнем.
- В значениях атрибутов парсер декодирует только `&quot;`, `&lt;`, `&gt;` и `&amp;`. Другие мнемоники, например `&nbsp;`, остаются текстом, и [saveHTML](save-html.md) выведет их как `&amp;nbsp;`.
- Объявление `<!DOCTYPE>` в документ не попадает, и [saveHTML](save-html.md) его не выводит.
- Код PHP в строке, например `<?php echo 1; ?>`, парсер сохраняет, а `saveHTML` возвращает его без изменений.

## Примеры

**Пример.** Код разбирает фрагмент и считает ссылки:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$document->loadHTML('<div id="news"><h2 class="title">Новости</h2><a href="/news/1/" class="link">Первая</a><a href="/news/2/" class="link hot" name="top">Вторая</a></div>');

echo count($document->getElementsByTagName('a'));
```

Код выведет `2`.

## Смотрите также

- [Document::saveHTML](save-html.md)
- [Document::getElementsByTagName](get-elements-by-tag-name.md)
