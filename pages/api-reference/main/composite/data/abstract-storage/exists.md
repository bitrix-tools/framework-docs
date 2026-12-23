---
title: Проверить, есть ли копия страницы AbstractStorage::exists
description: Метод AbstractStorage::exists проверяет, есть ли в хранилище композитного кеша копия страницы.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AbstractStorage::exists` проверяет, есть ли в хранилище копия страницы. Метод `Bitrix\Main\Composite\Page::exists` вызывает его.

Композитный сайт проверяет копию, когда заканчивает строить страницу. Если копии нет, он записывает новую.

Сигнатура метода в классе `Bitrix\Main\Composite\Data\AbstractStorage`:

```php
abstract public function exists()
```

## Возвращаемое значение

Метод возвращает `true`, если копия есть, и `false`, если нет.

## Особенности

- Класс `FileStorage` проверяет файл на диске.
- Класс `MemcachedStorage` проверяет запись со свойствами копии, а не саму копию. Сервер Memcached может вытеснить копию раньше, чем свойства. Тогда метод `exists` возвращает `true`, а [read](read.md) — `false`. Объект запоминает свойства при первом обращении и больше не запрашивает их у сервера.

## Примеры

**Пример.** Код проверяет копию страницы до записи и после нее. Код хранит копию в файле `/bitrix/html_pages/demo_api/units.html` и удаляет ее в блоке `finally`:

```php
<?php
use Bitrix\Main\Composite\Data\FileStorage;
use Bitrix\Main\Composite\Helper;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$html = '<p>kg</p>';
$storage = new FileStorage('/demo_api/units.html', [], Helper::getOptions());

var_dump($storage->exists());

try
{
    $storage->write($html, md5($html));

    var_dump($storage->exists());
}
finally
{
    $storage->delete();
}
```

Код выведет:

```text
bool(false)
bool(true)
```

## Смотрите также

- [AbstractStorage::read](read.md)
- [AbstractStorage::getLastModified](get-last-modified.md)
