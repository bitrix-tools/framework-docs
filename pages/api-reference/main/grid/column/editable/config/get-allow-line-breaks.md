---
title: Проверить, разрешены ли переносы строк Config::getAllowLineBreaks
description: Метод Grid\Column\Editable\Config::getAllowLineBreaks проверяет, разрешены ли переносы строк в многострочном поле ввода TEXTAREA редактируемой колонки грида.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Config::getAllowLineBreaks` проверяет, разрешены ли переносы строк в многострочном поле ввода.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\Editable\Config`:

```php
public function getAllowLineBreaks(): bool
```

## Возвращаемое значение

Метод возвращает `true`, если тип поля ввода `TEXTAREA` и переносы разрешили методом [setAllowLineBreaks](set-allow-line-breaks.md). Иначе метод возвращает `false`.

## Примеры

**Пример.** Код проверяет признак до и после вызова `setAllowLineBreaks`:

```php
<?php
use Bitrix\Main\Grid\Column\Editable\Config;
use Bitrix\Main\Grid\Editor\Types;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$config = new Config('DESCRIPTION', Types::TEXTAREA);

var_dump($config->getAllowLineBreaks());

$config->setAllowLineBreaks(true);

var_dump($config->getAllowLineBreaks());
```

Код выведет:

```text
bool(false)
bool(true)
```

## Смотрите также

- [Config::setAllowLineBreaks](set-allow-line-breaks.md)
- [Config::toArray](to-array.md)
