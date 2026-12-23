---
title: Проверить вывод текста как HTML Hint::isHtml
description: Метод Grid\Column\UI\Hint::isHtml сообщает, выводит ли грид текст подсказки как HTML-разметку.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Hint::isHtml` возвращает признак вывода текста подсказки как HTML. Компонент `main.ui.grid` передает результат метода в ключ заголовка `hintHtml`.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\UI\Hint`:

```php
public function isHtml(): bool
```

## Возвращаемое значение

Метод возвращает `true`, если признак включен конструктором или методом [setHtml](set-html.md). Иначе возвращает `false`.

## Примеры

**Пример.** Код проверяет признак у двух подсказок и выключает его:

```php
<?php
use Bitrix\Main\Grid\Column\UI\Hint;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$plain = new Hint('Цена с НДС');
$html = (new Hint('<b>Цена</b> с НДС'))->setHtml(true);

var_dump($plain->isHtml());
var_dump($html->isHtml());

$html->setHtml(false);

var_dump($html->isHtml());
```

Код выведет:

```text
bool(false)
bool(true)
bool(false)
```

## Смотрите также

- [Hint::setHtml](set-html.md)
- [Hint::isInteractivity](is-interactivity.md)
