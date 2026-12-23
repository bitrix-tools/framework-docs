---
title: Создать подсказку Hint::__construct
description: Конструктор Grid\Column\UI\Hint создает подсказку заголовка колонки с текстом, признаком вывода текста как HTML и признаком интерактивного режима.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `Hint::__construct` создает объект подсказки заголовка колонки. Конструктор вызывается и при передаче текста в ключе `hint` массива параметров [колонки](../../column/construct.md).

Сигнатура метода в классе `Bitrix\Main\Grid\Column\UI\Hint`:

```php
public function __construct(string $text, bool $isHtml = false, bool $isInteractivity = false)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| text\* | `string` | Текст подсказки |
| isHtml | `bool` | Значение `true` разрешает HTML-разметку в тексте подсказки. По умолчанию — `false` |
| isInteractivity | `bool` | Значение `true` оставляет подсказку открытой, пока курсор находится над ней. По умолчанию — `false` |

## Возвращаемое значение

Конструктор не возвращает значение.

## Примеры

**Пример.** Код создает две подсказки и выводит их свойства:

```php
<?php
use Bitrix\Main\Grid\Column\UI\Hint;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$plain = new Hint('Цена с НДС');

var_dump($plain->getText());
var_dump($plain->isHtml());
var_dump($plain->isInteractivity());

$withFlags = new Hint('Цена с НДС', true, true);

var_dump($withFlags->isHtml());
var_dump($withFlags->isInteractivity());
```

Код выведет:

```text
string(18) "Цена с НДС"
bool(false)
bool(false)
bool(true)
bool(true)
```

## Смотрите также

- [Hint::setText](set-text.md)
- [Hint::setHtml](set-html.md)
- [Grid\Column\Column](../../column/index.md)
