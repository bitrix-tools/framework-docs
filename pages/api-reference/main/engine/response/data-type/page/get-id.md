---
title: Получить идентификатор списка Page::getId
description: Метод Page::getId возвращает идентификатор списка — ключ, под которым записи попадают в ответ.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Page::getId` возвращает идентификатор списка, который передали в конструктор. Под этим ключом записи попадают в ответ контроллера.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\DataType\Page`:

```php
public function getId()
```

## Возвращаемое значение

Метод возвращает идентификатор списка, например `units`.

## Примеры

**Пример.** Код создает страницу списка и выводит ее идентификатор:

```php
<?php
use Bitrix\Main\Engine\Response\DataType\Page;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$page = new Page('units', ['kg', 'g'], 2);

echo $page->getId();
```

Код выведет `units`.

## Смотрите также

- [Page::toArray](to-array.md)
