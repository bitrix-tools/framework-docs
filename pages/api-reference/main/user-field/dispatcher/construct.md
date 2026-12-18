---
title: Создать отдельный объект Dispatcher::__construct
description: Конструктор Dispatcher создает объект, который не связан с общим объектом из instance, и готовит коллекцию ошибок и сборщик ресурсов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `Dispatcher::__construct` создает отдельный объект класса. Объект не связан с общим объектом из [instance](instance.md) и хранит собственные накопленные поля, ошибки и объект вывода.

Конструктор нужен, когда код должен обработать поля, не затрагивая состояние общего объекта. Серверные скрипты ядра создают объект через `instance()`.

Сигнатура метода в классе `Bitrix\Main\UserField\Dispatcher`:

```php
public function __construct()
```

## Возвращаемое значение

Конструктор ничего не возвращает. Он создает коллекцию ошибок `ErrorCollection` и сборщик ресурсов `AssetCollector`.

## Примеры

**Пример.** Код создает отдельный объект и проверяет, что он отличается от общего:

```php
<?php
use Bitrix\Main\UserField\Dispatcher;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$shared = Dispatcher::instance();
$own = new Dispatcher();

var_dump($shared === $own);
```

Код выведет `bool(false)`.

## Смотрите также

- [instance](instance.md)
- [getResult](get-result.md)
