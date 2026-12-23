---
title: Удалить все копии страниц AbstractStorage::deleteAll
description: Метод AbstractStorage::deleteAll удаляет из хранилища композитного кеша копии всех страниц.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AbstractStorage::deleteAll` удаляет копии всех страниц, а не только страницы с ключом объекта. Метод `Bitrix\Main\Composite\Page::deleteAll` вызывает его.

{% note warning "" %}

После вызова сервер строит каждую страницу заново, и нагрузка на сайт растет. Класс `MemcachedStorage` очищает весь сервер Memcached, поэтому пропадут и данные, которые другой код хранит на том же сервере. Чтобы сбросить одну страницу, вызовите метод `Page::delete`.

{% endnote %}

Если нужно удалить весь композитный кеш, вызывайте `Page::deleteAll`. Этот метод дополнительно сбрасывает счетчик размера кеша и очищает список страниц в административном разделе.

Сигнатура метода в классе `Bitrix\Main\Composite\Data\AbstractStorage`:

```php
abstract public function deleteAll()
```

## Возвращаемое значение

Метод возвращает `true`, если удалил копии, и `false`, если нет.

| Класс | Когда возвращает `false` |
| --- | --- |
| `FileStorage` | Метод не удалил ни одного байта, например потому, что кеш уже пуст |
| `MemcachedStorage` | Нет соединения с сервером или сервер не выполнил очистку |

Метод `Page::deleteAll` не проверяет этот результат.

## Особенности

Класс `FileStorage` удаляет файлы из каталога `/bitrix/html_pages/`, но оставляет служебные файлы, например `.config.php` с настройками композитного сайта и `.htaccess`.

## Примеры

**Пример.** Хранилище `DemoPageStorage` держит копии в памяти, поэтому пример не затрагивает композитный кеш сайта. Код записывает копии двух страниц и удаляет обе через объект первой страницы:

```php
<?php
use Bitrix\Main\Composite\Data\AbstractStorage;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoPageStorage extends AbstractStorage
{
    private static array $pages = [];

    public function write($content, $md5)
    {
        self::$pages[$this->cacheKey] = $content;

        return strlen($content);
    }

    public function read()
    {
        return self::$pages[$this->cacheKey] ?? false;
    }

    public function exists()
    {
        return isset(self::$pages[$this->cacheKey]);
    }

    public function delete()
    {
        $size = $this->getSize();
        unset(self::$pages[$this->cacheKey]);

        return $size;
    }

    public function deleteAll()
    {
        self::$pages = [];

        return true;
    }

    public function getMd5()
    {
        return $this->exists() ? md5($this->read()) : false;
    }

    public function shouldCountQuota()
    {
        return false;
    }

    public function getLastModified()
    {
        return $this->exists() ? time() : false;
    }

    public function getSize()
    {
        return $this->exists() ? strlen($this->read()) : false;
    }
}

$weight = new DemoPageStorage('/demo_api/weight.html', [], []);
$length = new DemoPageStorage('/demo_api/length.html', [], []);

$weight->write('<p>kg</p>', md5('<p>kg</p>'));
$length->write('<p>m</p>', md5('<p>m</p>'));

var_dump($length->exists());

$weight->deleteAll();

var_dump($length->exists());
```

Код выведет:

```text
bool(true)
bool(false)
```

## Смотрите также

- [AbstractStorage::delete](delete.md)
- [Композитный сайт](../../../../../performance/composite-site.md)
