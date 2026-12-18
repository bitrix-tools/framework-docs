---
title: Получить название Column::getName
description: Метод Grid\Column\Column::getName возвращает название колонки грида или null, если название не задали.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Column::getName` возвращает название колонки.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\Column`:

```php
public function getName(): ?string
```

## Возвращаемое значение

Метод возвращает строку, которую передали в метод [setName](set-name.md) или в ключ `name` конструктора. Если название не задали, метод возвращает `null`.

Метод не подставляет идентификатор вместо пустого названия. Это делает компонент `main.ui.grid` при выводе заголовка.

## Примеры

**Пример.** Код выводит название колонки с ключом `name` и колонки без названия:

```php
<?php
use Bitrix\Main\Grid\Column\Column;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$title = new Column('TITLE', ['name' => 'Title']);
$code = new Column('CODE');

echo $title->getName() . PHP_EOL;
var_dump($code->getName());
```

Код выведет:

```text
Title
NULL
```

## Смотрите также

- [Column::setName](set-name.md)
