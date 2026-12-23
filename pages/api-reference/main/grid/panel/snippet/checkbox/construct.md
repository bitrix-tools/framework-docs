---
title: Создать флажок Checkbox::__construct
description: Конструктор Grid\Panel\Snippet\Checkbox создает флажок панели действий грида с типом CHECKBOX и уникальным идентификатором с префиксом panel_control_.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `Checkbox::__construct` создает флажок панели групповых действий. Конструктор задает тип и идентификатор. Остальные свойства задайте сеттерами.

Сигнатура метода в классе `Bitrix\Main\Grid\Panel\Snippet\Checkbox`:

```php
public function __construct()
```

## Особенности

- Конструктор задает тип `CHECKBOX` — значение константы `Bitrix\Main\Grid\Panel\Types::CHECKBOX`. Класс не объявляет метод, который меняет тип.
- Идентификатор состоит из префикса `panel_control_` и результата функции `uniqid()`, поэтому у каждого объекта он свой. Постоянный идентификатор задайте методом [setId](set-id.md).
- Имя, значение, CSS-класс и подпись — пустые строки.
- Действий у нового флажка нет. Передайте объект [Onchange](../onchange/index.md) методом [setOnchange](set-onchange.md) до вызова [toArray](to-array.md).

## Примеры

**Пример.** Код создает флажок, передает ему только обязательный объект `Onchange` и показывает, какие значения задал конструктор:

```php
<?php
use Bitrix\Main\Grid\Panel\Snippet\Checkbox;
use Bitrix\Main\Grid\Panel\Snippet\Onchange;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$checkbox = new Checkbox();
$checkbox->setOnchange(new Onchange());

$data = $checkbox->toArray();

echo $data['TYPE'] . PHP_EOL;
var_dump(str_starts_with($data['ID'], 'panel_control_'));
var_dump($data['VALUE']);
```

Код выведет:

```text
CHECKBOX
bool(true)
string(0) ""
```

## Смотрите также

- [Checkbox::setId](set-id.md)
- [Checkbox::toArray](to-array.md)
