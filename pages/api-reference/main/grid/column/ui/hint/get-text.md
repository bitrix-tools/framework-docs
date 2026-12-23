---
title: Получить текст подсказки Hint::getText
description: Метод Grid\Column\UI\Hint::getText возвращает текст подсказки заголовка колонки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Hint::getText` возвращает текст подсказки, который хранит объект. Компонент `main.ui.grid` передает результат метода в ключ заголовка `hint`.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\UI\Hint`:

```php
public function getText(): string
```

## Возвращаемое значение

Метод возвращает текст, сохраненный конструктором или методом [setText](set-text.md), без преобразований. Пустая строка тоже возвращается как есть.

## Примеры

**Пример.** Код выводит текст подсказки до и после замены:

```php
<?php
use Bitrix\Main\Grid\Column\UI\Hint;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$hint = new Hint('Цена с НДС');

var_dump($hint->getText());

$hint->setText('Цена без НДС');

var_dump($hint->getText());
```

Код выведет:

```text
string(18) "Цена с НДС"
string(22) "Цена без НДС"
```

## Смотрите также

- [Hint::setText](set-text.md)
- [Hint::isHtml](is-html.md)
