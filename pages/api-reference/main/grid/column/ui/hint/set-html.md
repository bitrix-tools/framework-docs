---
title: Задать вывод текста как HTML Hint::setHtml
description: Метод Grid\Column\UI\Hint::setHtml включает и выключает вывод текста подсказки как HTML-разметки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Hint::setHtml` задает, выводит ли грид текст подсказки как HTML. Значение попадает в ключ заголовка `hintHtml` и в атрибут `data-hint-html` расширения [ui.hint](../../../../../../ui/hint.md).

Сигнатура метода в классе `Bitrix\Main\Grid\Column\UI\Hint`:

```php
public function setHtml(bool $value): self
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `bool` | Значение `true` разрешает HTML-разметку в тексте подсказки, `false` запрещает |

## Возвращаемое значение

Метод возвращает тот же объект `Hint`, поэтому вызовы можно объединять в цепочку.

## Особенности

Когда признак включен, грид выводит текст подсказки как HTML. Класс не экранирует текст и не очищает разметку. Пользовательские данные экранируйте до создания объекта, например методом `Bitrix\Main\Text\HtmlFilter::encode`. Тот же прием описан для ключа `hintHtml` в статье [Грид main.ui.grid](../../../../../../ui/main-ui-grid.md).

## Примеры

**Пример.** Код включает HTML-разметку и экранирует пользовательский текст перед передачей в подсказку:

```php
<?php
use Bitrix\Main\Grid\Column\UI\Hint;
use Bitrix\Main\Text\HtmlFilter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$hint = (new Hint('<b>Цена</b> с НДС'))->setHtml(true);

var_dump($hint->isHtml());

$userText = '<b>Цена</b> с НДС';
$safeHint = (new Hint(HtmlFilter::encode($userText)))->setHtml(true);

var_dump($safeHint->getText());
```

Код выведет:

```text
bool(true)
string(37) "&lt;b&gt;Цена&lt;/b&gt; с НДС"
```

## Смотрите также

- [Hint::isHtml](is-html.md)
- [Hint::setInteractivity](set-interactivity.md)
- [Подсказки ui.hint](../../../../../../ui/hint.md)
