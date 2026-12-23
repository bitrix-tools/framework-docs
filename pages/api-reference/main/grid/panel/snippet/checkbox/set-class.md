---
title: Задать CSS-класс Checkbox::setClass
description: Метод Grid\Panel\Snippet\Checkbox::setClass задает CSS-класс флажка панели действий грида — значение ключа CLASS.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Checkbox::setClass` задает CSS-класс флажка в его описании.

Сигнатура метода в классе `Bitrix\Main\Grid\Panel\Snippet\Checkbox`:

```php
public function setClass($class = "")
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| class | `string` | Задает один или несколько CSS-классов через пробел. По умолчанию — пустая строка |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает тот же объект `Checkbox`, поэтому вызовы можно объединить в цепочку.

## Особенности

- Метод [toArray](to-array.md) записывает класс в ключ `CLASS`.
- Шаблон компонента `main.ui.grid` выводит этот класс только у флажка «Для всех» с именем `action_all_rows_`. Класс попадает в HTML без экранирования, поэтому не передавайте в метод данные пользователя.
- Класс из описания не влияет на вид остальных флажков. Чтобы изменить вид своего флажка, обратитесь в CSS к его контейнеру по идентификатору из метода [setId](set-id.md).
- Скрипт грида находит флажок «Для всех» по классу `main-grid-for-all-checkbox`. Не задавайте этот класс своему флажку.

## Примеры

**Пример.** Код задает флажку CSS-класс и выводит его из описания флажка:

```php
<?php
use Bitrix\Main\Grid\Panel\Snippet\Checkbox;
use Bitrix\Main\Grid\Panel\Snippet\Onchange;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$checkbox =
    (new Checkbox())
        ->setClass('demo-notify-checkbox')
        ->setOnchange(new Onchange())
;

echo $checkbox->toArray()['CLASS'];
```

Код выведет `demo-notify-checkbox`.

## Смотрите также

- [Checkbox::setId](set-id.md)
- [Checkbox::toArray](to-array.md)
