---
title: Получить имя модуля Module::getName
description: Метод Module::getName возвращает имя модуля JS-пакета, по которому сборка находит модуль.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Module::getName` возвращает имя модуля — ключ, по которому [Builder::getModule](../builder/get-module.md) находит модуль в сборке.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Module`:

```php
public function getName()
```

## Возвращаемое значение

Имя модуля в том виде, в каком его передали в конструктор. Метод не приводит значение к строке и не проверяет его тип.

## Особенности

То же значение возвращает приведение объекта к строке: метод `__toString` вызывает `getName`.

## Примеры

**Пример.** Код выводит имя модуля методом и приведением объекта к строке:

```php
<?php
use Bitrix\Main\Web\WebPacker\Module;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$module = new Module('demo.module');

echo $module->getName() . PHP_EOL;
echo $module . PHP_EOL;
```

Код выведет:

```text
demo.module
demo.module
```

## Смотрите также

- [Module::__construct](construct.md)
