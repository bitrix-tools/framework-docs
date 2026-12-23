---
title: Удалить копию страницы AbstractStorage::delete
description: Метод AbstractStorage::delete удаляет копию страницы из хранилища композитного кеша и возвращает число освобожденных байтов или false.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AbstractStorage::delete` удаляет копию одной страницы, ключ которой передали в [конструктор](construct.md). Метод `Bitrix\Main\Composite\Page::delete` вызывает его.

Чтобы сбросить композитный кеш страницы в коде приложения, вызывайте `Page::delete`. Этот метод дополнительно уменьшает счетчик размера кеша и удаляет страницу из списка в административном разделе.

Сигнатура метода в классе `Bitrix\Main\Composite\Data\AbstractStorage`:

```php
abstract public function delete()
```

## Возвращаемое значение

Метод возвращает число байтов, которые освободил. Если удалить копию не удалось, метод возвращает `false`.

Строго сравнивайте результат с `false`. Число `0` означает, что метод удалил копию, но ее размер неизвестен. Класс `MemcachedStorage` возвращает `0`, если свойства копии уже пропали с сервера.

## Особенности

- Класс `FileStorage` возвращает `false` и в том случае, если файла нет.
- После удаления файла класс `FileStorage` удаляет и его каталог, если в нем не осталось файлов.

## Примеры

**Пример.** Код записывает копию страницы в файл `/bitrix/html_pages/demo_api/units.html` и удаляет ее дважды:

```php
<?php
use Bitrix\Main\Composite\Data\FileStorage;
use Bitrix\Main\Composite\Helper;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$html = '<p>kg</p>';
$storage = new FileStorage('/demo_api/units.html', [], Helper::getOptions());
$storage->write($html, md5($html));

var_dump($storage->delete());
var_dump($storage->delete());
```

Код выведет:

```text
int(9)
bool(false)
```

Второй вызов вернул `false`, потому что файла уже нет.

## Смотрите также

- [AbstractStorage::deleteAll](delete-all.md)
- [AbstractStorage::getSize](get-size.md)
