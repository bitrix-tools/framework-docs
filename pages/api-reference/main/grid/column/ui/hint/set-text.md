---
title: Задать текст подсказки Hint::setText
description: Метод Grid\Column\UI\Hint::setText заменяет текст подсказки заголовка колонки и возвращает объект для цепочки вызовов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Hint::setText` заменяет текст подсказки, который хранит объект. Метод вызывается, когда текст нужно изменить после создания подсказки.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\UI\Hint`:

```php
public function setText(string $value): self
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `string` | Новый текст подсказки |

## Возвращаемое значение

Метод возвращает тот же объект `Hint`, поэтому вызовы можно объединять в цепочку.

## Примеры

**Пример.** Код заменяет текст подсказки и проверяет, что метод вернул тот же объект:

```php
<?php
use Bitrix\Main\Grid\Column\UI\Hint;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$hint = new Hint('Подсказка в заголовке');
$result = $hint->setText('Цена с НДС');

var_dump($result === $hint);
var_dump($hint->getText());
```

Код выведет:

```text
bool(true)
string(18) "Цена с НДС"
```

## Смотрите также

- [Hint::getText](get-text.md)
- [Hint::setHtml](set-html.md)
