---
title: Проверить, нужно ли учитывать размер в квоте AbstractStorage::shouldCountQuota
description: Метод AbstractStorage::shouldCountQuota проверяет, нужно ли прибавлять размер копий страниц к счетчику композитного кеша.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AbstractStorage::shouldCountQuota` проверяет, нужно ли учитывать размер копий страниц. Композитный сайт сравнивает этот размер с дисковой квотой из своих настроек.

Сигнатура метода в классе `Bitrix\Main\Composite\Data\AbstractStorage`:

```php
abstract public function shouldCountQuota()
```

## Возвращаемое значение

Метод возвращает `true`, если размер нужно учитывать, и `false`, если нет.

| Класс | Результат |
| --- | --- |
| `FileStorage` | `true` |
| `MemcachedStorage` | `false`. Сервер Memcached сам ограничивает память |

## Когда ядро вызывает метод {#calls}

Если метод вернул `true`, класс `Bitrix\Main\Composite\Page` меняет счетчик размера кеша:

- после записи прибавляет разницу между новым и прежним размером копии,
- после удаления страницы вычитает число байтов, которое вернул метод [delete](delete.md),
- после удаления всех страниц обнуляет счетчик.

Результат влияет и на список страниц в административном разделе. Если метод вернул `false`, а сбор статистики в настройках композитного сайта отключен, система не добавляет страницу в список.

## Особенности

Перед записью страницы ядро освобождает место в квоте только для класса `FileStorage`. Для другого хранилища значение `true` меняет счетчик, но не запускает удаление старых страниц.

## Примеры

**Пример.** Код проверяет, нужно ли учитывать размер копий файлового хранилища. Объект хранилища не создает файл:

```php
<?php
use Bitrix\Main\Composite\Data\FileStorage;
use Bitrix\Main\Composite\Helper;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$storage = new FileStorage('/demo_api/units.html', [], Helper::getOptions());

var_dump($storage->shouldCountQuota());
```

Код выведет `bool(true)`.

## Смотрите также

- [AbstractStorage::getSize](get-size.md)
- [Готовые хранилища](index.md#implementations)
