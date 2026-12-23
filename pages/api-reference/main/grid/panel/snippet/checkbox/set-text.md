---
title: Задать подпись Checkbox::setText
description: Метод Grid\Panel\Snippet\Checkbox::setText задает подпись флажка панели действий грида — значение ключа LABEL.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Checkbox::setText` задает подпись рядом с флажком.

Сигнатура метода в классе `Bitrix\Main\Grid\Panel\Snippet\Checkbox`:

```php
public function setText($text = "")
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| text | `string` | Задает подпись флажка. По умолчанию — пустая строка |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает тот же объект `Checkbox`, поэтому вызовы можно объединить в цепочку.

## Особенности

- Метод [toArray](to-array.md) записывает подпись в ключ `LABEL`, а не в `TEXT`, как у кнопки [Button](../button/index.md).
- Экранирование зависит от того, как флажок попал на панель. Если флажок лежит в группе `ITEMS`, шаблон компонента `main.ui.grid` экранирует подпись сам. Если флажок создает действие `Actions::CREATE` другого элемента, скрипт панели выводит подпись как HTML. Во втором случае экранируйте данные пользователя методом [HtmlFilter::encode](../../../../text/html-filter/encode.md) до вызова `setText`.
- Для флажка «Для всех» с именем `action_all_rows_` шаблон выводит стандартную подпись на текущем языке и не использует текст из описания.
- Метод не переводит текст. Получите подпись из своего языкового файла.

## Примеры

**Пример.** Код задает подпись и выводит ее из описания флажка:

```php
<?php
use Bitrix\Main\Grid\Panel\Snippet\Checkbox;
use Bitrix\Main\Grid\Panel\Snippet\Onchange;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$checkbox =
    (new Checkbox())
        ->setText('Notify owner')
        ->setOnchange(new Onchange())
;

echo $checkbox->toArray()['LABEL'];
```

Код выведет `Notify owner`.

## Смотрите также

- [Checkbox::setName](set-name.md)
- [Checkbox::toArray](to-array.md)
