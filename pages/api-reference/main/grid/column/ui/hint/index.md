---
title: Grid\Column\UI\Hint — подсказка заголовка колонки
description: Класс Bitrix\Main\Grid\Column\UI\Hint хранит текст подсказки рядом с названием колонки грида, признак вывода текста как HTML и признак интерактивного режима.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Grid\Column\UI`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Hint` хранит подсказку, которая открывается рядом с названием колонки в заголовке грида. Объект создают, когда подсказке колонки нужен свой текст, HTML-разметка или интерактивный режим.

В грид подсказка попадает двумя способами. Первый — передать объект в метод `setHint`. Метод объявлен в трейте `Bitrix\Main\Grid\Column\UI\ColumnFields`, строка таблицы «Вид колонки» есть на странице [Grid\Column\Column](../../column/index.md#view). Второй способ — задать текст в ключе `hint` массива параметров [конструктора колонки](../../column/construct.md).

Ключи `hintHtml` и `hintInteractivity` рядом с текстом задают два признака подсказки. Конструктор колонки учитывает эти ключи, только если значение логическое, `true` или `false`. Строку `'Y'` или число `1` конструктор пропускает, и признак остается `false`.

Компонент `main.ui.grid` читает объект методами `getText`, `isHtml` и `isInteractivity` и переносит значения в ключи заголовка `hint`, `hintHtml` и `hintInteractivity`. Шаблон выводит эти ключи атрибутами `data-hint`, `data-hint-html` и `data-hint-interactivity` расширения [ui.hint](../../../../../../ui/hint.md).

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает подсказку с текстом и двумя признаками | |
| [setText](set-text.md) | Задает текст подсказки | |
| [getText](get-text.md) | Возвращает текст подсказки | |
| [setHtml](set-html.md) | Задает вывод текста как HTML | |
| [isHtml](is-html.md) | Проверяет, выводится ли текст как HTML | |
| [setInteractivity](set-interactivity.md) | Задает интерактивный режим подсказки | |
| [isInteractivity](is-interactivity.md) | Проверяет интерактивный режим подсказки | |

## Особенности

- Методы `setText`, `setHtml` и `setInteractivity` возвращают тот же объект, поэтому вызовы объединяют в цепочку.
- Методы `getText`, `isHtml` и `isInteractivity` возвращают сохраненное значение без проверок и преобразований. Класс не проверяет длину текста, не запрещает пустую строку и не ограничивает набор тегов.
- Когда метод `isHtml` возвращает `true`, грид выводит текст подсказки как HTML. Класс не экранирует текст, поэтому пользовательские данные экранируйте до создания объекта, например методом `Bitrix\Main\Text\HtmlFilter::encode`. Ключ `hintHtml` описан в статье [Грид main.ui.grid](../../../../../../ui/main-ui-grid.md).

## Примеры

**Пример.** Код задает подсказку колонки объектом и те же значения ключами конструктора:

```php
<?php
use Bitrix\Main\Grid\Column\Column;
use Bitrix\Main\Grid\Column\UI\Hint;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$column = new Column('PRICE', ['name' => 'Цена']);
$column->setHint(new Hint('Цена с НДС', false, true));

var_dump($column->getHint()->getText());
var_dump($column->getHint()->isHtml());
var_dump($column->getHint()->isInteractivity());

$fromParams = new Column('SUM', [
    'name' => 'Сумма',
    'hint' => 'Сумма по всем позициям',
    'hintHtml' => false,
    'hintInteractivity' => true,
]);

var_dump($fromParams->getHint()->getText());
var_dump($fromParams->getHint()->isInteractivity());
```

Код выведет:

```text
string(18) "Цена с НДС"
bool(false)
bool(true)
string(41) "Сумма по всем позициям"
bool(true)
```

## Смотрите также

- [Grid\Column\UI\Icon](../icon/index.md)
- [Grid\Column\UI\Layout](../layout/index.md)
- [Grid\Column\Column](../../column/index.md)
- [Подсказки ui.hint](../../../../../../ui/hint.md)
