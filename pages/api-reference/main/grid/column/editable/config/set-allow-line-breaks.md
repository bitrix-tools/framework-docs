---
title: Разрешить переносы строк Config::setAllowLineBreaks
description: Метод Grid\Column\Editable\Config::setAllowLineBreaks разрешает переносы строк клавишей Enter в многострочном поле ввода TEXTAREA редактируемой колонки грида.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Config::setAllowLineBreaks` разрешает или запрещает переносы строк в многострочном поле ввода. Метод действует только для поля типа `TEXTAREA`.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\Editable\Config`:

```php
public function setAllowLineBreaks(bool $value): self
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `bool` | Задает признак. Значение `true` разрешает переносы строк |

## Возвращаемое значение

Метод возвращает тот же объект `Config`, поэтому вызовы можно объединить в цепочку.

## Особенности

- Если тип поля ввода не `TEXTAREA`, метод ничего не записывает.
- По умолчанию клавиша Enter в поле ввода нажимает кнопку «Сохранить» грида. С разрешенными переносами Enter без Ctrl, Alt и Cmd добавляет новую строку в поле.
- Метод [toArray](to-array.md) добавляет ключ `ALLOW_LINE_BREAKS` со значением `true`, только если переносы разрешили.

## Примеры

**Пример.** Код разрешает переносы строк в многострочном поле и в однострочном:

```php
<?php
use Bitrix\Main\Grid\Column\Editable\Config;
use Bitrix\Main\Grid\Editor\Types;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$description =
    (new Config('DESCRIPTION', Types::TEXTAREA))
        ->setAllowLineBreaks(true)
;

$title =
    (new Config('TITLE'))
        ->setAllowLineBreaks(true)
;

var_dump($description->getAllowLineBreaks());
var_dump($title->getAllowLineBreaks());
```

Код выведет:

```text
bool(true)
bool(false)
```

## Смотрите также

- [Config::getAllowLineBreaks](get-allow-line-breaks.md)
- [Config::toArray](to-array.md)
