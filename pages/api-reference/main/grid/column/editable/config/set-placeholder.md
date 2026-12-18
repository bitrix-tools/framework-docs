---
title: Задать подсказку в пустом поле Config::setPlaceholder
description: Метод Grid\Column\Editable\Config::setPlaceholder задает подсказку, которую поле ввода редактируемой колонки грида показывает, пока в нем нет значения.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Config::setPlaceholder` задает подсказку в пустом поле ввода. Скрипт грида выводит ее в атрибуте `placeholder`.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\Editable\Config`:

```php
public function setPlaceholder(string $value): self
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `string` | Задает текст подсказки |

## Возвращаемое значение

Метод возвращает тот же объект `Config`, поэтому вызовы можно объединить в цепочку.

## Особенности

- Метод [toArray](to-array.md) записывает подсказку в ключ `PLACEHOLDER`. Если метод не вызывали, ключа нет.
- Пустая строка тоже попадает в ключ `PLACEHOLDER`, но скрипт грида выводит подсказку, только если строка не пустая.
- Скрипт грида экранирует подсказку при выводе.
- У класса нет метода для чтения подсказки. Значение есть только в результате `toArray`.

## Примеры

**Пример.** Код задает подсказку числовому полю:

```php
<?php
use Bitrix\Main\Grid\Column\Editable\Config;
use Bitrix\Main\Grid\Editor\Types;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$config =
    (new Config('PRICE', Types::NUMBER))
        ->setPlaceholder('0.00')
;

echo $config->toArray()['PLACEHOLDER'];
```

Код выведет `0.00`.

## Смотрите также

- [Config::setDisabled](set-disabled.md)
- [Config::toArray](to-array.md)
