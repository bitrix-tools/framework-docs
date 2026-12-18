---
title: Задать идентификатор Button::setId
description: Метод Grid\Panel\Snippet\Button::setId задает идентификатор кнопки панели действий грида вместо случайного идентификатора из конструктора.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Button::setId` задает идентификатор кнопки. Если метод не вызвать, у кнопки остается случайный идентификатор, который задал [конструктор](construct.md).

Сигнатура метода в классе `Bitrix\Main\Grid\Panel\Snippet\Button`:

```php
public function setId($id = "")
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| id | `string` | Задает идентификатор кнопки. По умолчанию — пустая строка |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает тот же объект `Button`, поэтому вызовы можно объединить в цепочку.

## Особенности

- Метод [toArray](to-array.md) записывает идентификатор в ключ `ID`.
- Шаблон компонента `main.ui.grid` выводит идентификатор в атрибут `id` контейнера кнопки. Сама кнопка получает атрибут `id` вида `<идентификатор>_control`. Поэтому идентификатор должен быть уникальным на странице.
- Готовые кнопки класса [Snippet](../index.md) используют идентификаторы `grid_edit_button`, `grid_remove_button`, `grid_save_button`, `grid_cancel_button` и `apply_button`. Скрипт грида сам находит кнопки по части этих идентификаторов и нажимает их. После обновления грида скрипт нажимает `grid_cancel_button`, по клавише Enter в редактируемой строке — `grid_save_button`. Не задавайте эти идентификаторы своей кнопке.
- Вызов без аргумента записывает пустую строку, а не восстанавливает случайный идентификатор.

## Примеры

**Пример.** Код задает кнопке постоянный идентификатор и выводит его:

```php
<?php
use Bitrix\Main\Grid\Panel\Snippet\Button;
use Bitrix\Main\Grid\Panel\Snippet\Onchange;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$button =
    (new Button())
        ->setId('demo_archive_button')
        ->setText('Archive')
        ->setOnchange(new Onchange())
;

echo $button->toArray()['ID'];
```

Код выведет `demo_archive_button`.

## Смотрите также

- [Button::__construct](construct.md)
- [Button::toArray](to-array.md)
