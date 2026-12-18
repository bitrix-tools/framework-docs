---
title: Создать кнопку Button::__construct
description: Конструктор Grid\Panel\Snippet\Button создает кнопку панели действий грида с типом BUTTON и уникальным идентификатором с префиксом panel_control_.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `Button::__construct` создает кнопку панели групповых действий. Конструктор задает тип и идентификатор. Остальные свойства задайте сеттерами.

Сигнатура метода в классе `Bitrix\Main\Grid\Panel\Snippet\Button`:

```php
public function __construct()
```

## Особенности

- Конструктор задает тип `BUTTON` — значение константы `Bitrix\Main\Grid\Panel\Types::BUTTON`. Сменить тип у объекта нельзя.
- Идентификатор состоит из префикса `panel_control_` и результата функции `uniqid()`, поэтому у каждого объекта он свой. Постоянный идентификатор задайте методом [setId](set-id.md).
- Имя, CSS-класс, текст и подсказка — пустые строки.
- Действий у новой кнопки нет. Передайте объект [Onchange](../onchange/index.md) методом [setOnchange](set-onchange.md) до вызова [toArray](to-array.md).

## Примеры

**Пример.** Код создает кнопку, передает ей только обязательный объект `Onchange` и показывает, какие значения задал конструктор:

```php
<?php
use Bitrix\Main\Grid\Panel\Snippet\Button;
use Bitrix\Main\Grid\Panel\Snippet\Onchange;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$button = new Button();
$button->setOnchange(new Onchange());

$data = $button->toArray();

echo $data['TYPE'] . PHP_EOL;
var_dump(str_starts_with($data['ID'], 'panel_control_'));
var_dump($data['TEXT']);
```

Код выведет:

```text
BUTTON
bool(true)
string(0) ""
```

## Смотрите также

- [Button::setId](set-id.md)
- [Button::toArray](to-array.md)
