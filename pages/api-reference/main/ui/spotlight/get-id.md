---
title: Получить идентификатор подсказки Spotlight::getId
description: Метод Spotlight::getId возвращает идентификатор подсказки, который передали в конструктор.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Spotlight::getId` возвращает идентификатор подсказки, который передали в [конструктор](construct.md).

Сигнатура метода в классе `Bitrix\Main\UI\Spotlight`:

```php
public function getId()
```

## Возвращаемое значение

Метод возвращает идентификатор, `string`.

## Примеры

**Пример.** Код выводит идентификатор подсказки, чтобы передать его JS-расширению:

```php
<?php
use Bitrix\Main\UI\Spotlight;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$spotlight = new Spotlight('demo-documents-button');

echo $spotlight->getId();
```

Код выведет `demo-documents-button`.

## Смотрите также

- [Spotlight::__construct](construct.md)
