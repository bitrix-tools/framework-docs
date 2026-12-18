---
title: Получить настройку массивом Config::toArray
description: Метод Grid\Column\Editable\Config::toArray возвращает настройку поля ввода массивом с ключами NAME, TYPE, PLACEHOLDER и DISABLED для скрипта грида.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Config::toArray` возвращает настройку поля ввода массивом. Компонент `main.ui.grid` передает этот массив в скрипт грида `BX.Grid.InlineEditor`, а скрипт по нему выводит поле в ячейке.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\Editable\Config`:

```php
public function toArray(): array
```

## Возвращаемое значение

Метод возвращает массив с ключами:

| Ключ | Тип | Описание |
| --- | --- | --- |
| `NAME` | `string` | Имя поля. Ключ есть всегда |
| `TYPE` | `string` | Тип поля ввода. Ключ есть всегда |
| `PLACEHOLDER` | `string` | Подсказка в пустом поле. Ключ есть, если вызвали метод [setPlaceholder](set-placeholder.md) |
| `DISABLED` | `bool` | Значение `true` делает поле недоступным для ввода. Ключ есть, если вызвали метод [setDisabled](set-disabled.md) |
| `ALLOW_LINE_BREAKS` | `bool` | Значение `true` разрешает переносы строк. Ключ есть только у поля типа `TEXTAREA`, если переносы разрешили методом [setAllowLineBreaks](set-allow-line-breaks.md) |

Наследники `Config` добавляют свои ключи. Например, `ListConfig` добавляет варианты списка в ключ `DATA`.

## Особенности

Ключи массива совпадают с ключами массива `editable` в описании колонки-массива компонента `main.ui.grid`. Подробнее — в разделе [Редактировать строки в таблице](../../../../../../ui/main-ui-grid.md#inline-edit).

## Примеры

**Пример.** Код выводит массив настройки до и после вызова сеттеров:

```php
<?php
use Bitrix\Main\Grid\Column\Editable\Config;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$config = new Config('TITLE');

print_r($config->toArray());

$config
    ->setPlaceholder('Unit title')
    ->setDisabled(false)
;

print_r($config->toArray());
```

Код выведет:

```text
Array
(
    [NAME] => TITLE
    [TYPE] => TEXT
)
Array
(
    [NAME] => TITLE
    [TYPE] => TEXT
    [PLACEHOLDER] => Unit title
    [DISABLED] =>
)
```

`print_r` выводит `false` пустой строкой, поэтому у ключа `DISABLED` значение не видно.

## Смотрите также

- [Column::getEditable](../../column/get-editable.md)
- [Грид main.ui.grid](../../../../../../ui/main-ui-grid.md)
