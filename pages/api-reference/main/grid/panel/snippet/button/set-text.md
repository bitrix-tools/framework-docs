---
title: Задать текст Button::setText
description: Метод Grid\Panel\Snippet\Button::setText задает текст кнопки панели действий грида. Панель выводит текст как HTML без экранирования.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Button::setText` задает текст на кнопке.

Сигнатура метода в классе `Bitrix\Main\Grid\Panel\Snippet\Button`:

```php
public function setText($text = "")
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| text | `string` | Задает текст кнопки. По умолчанию — пустая строка |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает тот же объект `Button`, поэтому вызовы можно объединить в цепочку.

## Особенности

- Метод [toArray](to-array.md) записывает текст в ключ `TEXT`.
- Шаблон компонента `main.ui.grid` и JS-панель выводят текст как HTML и не экранируют его. Если текст содержит данные пользователя или значения из базы данных, экранируйте его методом [HtmlFilter::encode](../../../../text/html-filter/encode.md) до вызова `setText`.
- Метод не переводит текст. Готовые кнопки класса [Snippet](../index.md) берут текст из языкового файла модуля `main`. Для своей кнопки получите текст из своего языкового файла.

## Примеры

**Пример.** Текст кнопки содержит название раздела из данных пользователя. Код экранирует его до вызова `setText`:

```php
<?php
use Bitrix\Main\Grid\Panel\Snippet\Button;
use Bitrix\Main\Grid\Panel\Snippet\Onchange;
use Bitrix\Main\Text\HtmlFilter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$sectionName = 'Archive <2026>';

$button =
    (new Button())
        ->setText('Move to ' . HtmlFilter::encode($sectionName))
        ->setOnchange(new Onchange())
;

echo $button->toArray()['TEXT'];
```

Код выведет `Move to Archive &lt;2026&gt;`.

## Смотрите также

- [Button::setTitle](set-title.md)
- [Button::toArray](to-array.md)
