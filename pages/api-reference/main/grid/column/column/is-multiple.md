---
title: Проверить, отмечена ли колонка как множественная Column::isMultiple
description: Метод Grid\Column\Column::isMultiple проверяет, отмечена ли колонка грида как множественная.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Column::isMultiple` проверяет, отмечена ли колонка как множественная — колонка поля, у которого может быть несколько значений.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\Column`:

```php
public function isMultiple(): bool
```

## Возвращаемое значение

Метод возвращает `true`, если колонку отметили методом [setMultiple](set-multiple.md) или ключом `multiple` конструктора. Иначе метод возвращает `false`.

## Примеры

**Пример.** Код проверяет колонку с ключом `multiple` и колонку без него:

```php
<?php
use Bitrix\Main\Grid\Column\Column;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$files = new Column('FILES', ['multiple' => true]);
$title = new Column('TITLE');

var_dump($files->isMultiple());
var_dump($title->isMultiple());
```

Код выведет:

```text
bool(true)
bool(false)
```

## Смотрите также

- [Column::setMultiple](set-multiple.md)
