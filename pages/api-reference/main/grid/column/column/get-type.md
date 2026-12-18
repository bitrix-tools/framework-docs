---
title: Получить тип Column::getType
description: Метод Grid\Column\Column::getType возвращает тип колонки грида, по умолчанию — text.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Column::getType` возвращает тип колонки. Значения типов — константы класса `Bitrix\Main\Grid\Column\Type`, список — на странице [setType](set-type.md).

Сигнатура метода в классе `Bitrix\Main\Grid\Column\Column`:

```php
public function getType(): string
```

## Возвращаемое значение

Метод возвращает непустую строку. Если тип не задали, метод возвращает `text` — значение константы `Type::TEXT`.

## Примеры

**Пример.** Код выводит тип колонки по умолчанию и тип колонки-флажка:

```php
<?php
use Bitrix\Main\Grid\Column\Column;
use Bitrix\Main\Grid\Column\Type;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$title = new Column('TITLE');
$active = new Column('ACTIVE', ['type' => Type::CHECKBOX]);

echo $title->getType() . PHP_EOL;
echo $active->getType();
```

Код выведет:

```text
text
checkbox
```

## Смотрите также

- [Column::setType](set-type.md)
