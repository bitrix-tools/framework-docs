---
title: AbstractStorage — хранилище композитного кеша
description: 'Абстрактный класс Bitrix\Main\Composite\Data\AbstractStorage описывает хранилище, в котором композитный сайт держит статическую копию страницы. Готовые хранилища — файлы и Memcached.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Composite\Data`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `AbstractStorage` описывает хранилище композитного кеша. Композитный сайт сохраняет в нем статическую копию страницы и отдает ее при следующих запросах. Один объект хранилища работает с копией одной страницы, которую определяет ключ кеша.

Код приложения обычно не работает с хранилищем напрямую. Класс `Bitrix\Main\Composite\Page` создает хранилище по настройкам композитного сайта и вызывает его методы. Кроме того, `Page` ведет счетчик размера кеша и список страниц в административном разделе. Поэтому записывайте и удаляйте копии страниц методами `Page`, а не методами хранилища.

Обращайтесь к хранилищу, если нужно узнать, есть ли копия страницы, когда ее изменили и сколько места она занимает. Метод `Page::getStorage` возвращает хранилище объекта `Page`, а метод `Page::getStaticHtmlStorage` создает хранилище по ключу кеша.

Подробнее о технологии — в статье [Композитный сайт](../../../../../performance/composite-site.md).

## Методы класса {#methods}

Все методы, кроме конструктора, абстрактные.

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает объект хранилища для одной страницы | |
| [write](write.md) | Записывает копию страницы | |
| [read](read.md) | Возвращает копию страницы | |
| [exists](exists.md) | Проверяет, есть ли копия страницы | |
| [delete](delete.md) | Удаляет копию страницы | |
| [deleteAll](delete-all.md) | Удаляет копии всех страниц | |
| [getMd5](get-md5.md) | Возвращает хеш копии | |
| [getLastModified](get-last-modified.md) | Возвращает время последнего изменения копии | |
| [getSize](get-size.md) | Возвращает размер копии в байтах | |
| [shouldCountQuota](should-count-quota.md) | Проверяет, нужно ли учитывать размер в квоте | |

## Готовые хранилища {#implementations}

Оба класса находятся в пространстве имен `Bitrix\Main\Composite\Data`. Классы финальные (`final`) — наследовать их нельзя.

| Класс | Где хранит копии | Квота |
| --- | --- | --- |
| `FileStorage` | В файлах каталога `/bitrix/html_pages/`. Ключ кеша — путь к файлу внутри этого каталога | Учитывает |
| `MemcachedStorage` | В Memcached через расширение PHP `memcache`. По умолчанию сжимает копию | Не учитывает |

Чтобы выбрать хранилище, откройте в административном разделе страницу *Настройки > Настройки продукта > Композитный сайт*. Метод `Page::getStaticHtmlStorage` читает настройку хранилища из ключа `STORAGE`.

| Значение `STORAGE` | Что возвращает метод |
| --- | --- |
| `files`, не задано или любое другое | Объект `FileStorage` |
| `memcached` | Объект `MemcachedStorage`, который соединяется с сервером из настроек композитного сайта. Если расширение `memcache` не загружено — `null` |
| `memcached_cluster` | Объект `MemcachedStorage`, который соединяется с серверами Memcached веб-кластера. Если расширение `memcache` не загружено — `null` |

Если хранилище равно `null`, система не сохраняет страницу в композитный кеш.

## Что реализует наследник {#extend}

Наследник реализует девять абстрактных методов. Конструктор базового класса сохраняет аргументы в защищенных свойствах, которые доступны наследнику:

- `cacheKey` — ключ кеша страницы,
- `configuration` — настройки хранилища,
- `htmlCacheOptions` — настройки композитного сайта.

{% note warning "" %}

Ядро выбирает только между `FileStorage` и `MemcachedStorage`. В ядре нет настройки или события, которые подключают к композитному сайту другой класс. Свой наследник нужен только в коде, который сам создает его объект, например в тестах.

{% endnote %}

Класс `Bitrix\Main\Composite\Responder` отдает посетителю готовую копию страницы. Он работает до подключения ядра и сам читает файлы или Memcached, без `AbstractStorage`.

## Примеры

**Пример.** Хранилище `DemoMemoryStorage` держит копии страниц в памяти до конца работы скрипта. Код записывает копию через один объект и читает ее через другой объект с тем же ключом:

```php
<?php
use Bitrix\Main\Composite\Data\AbstractStorage;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoMemoryStorage extends AbstractStorage
{
    private static array $pages = [];

    public function write($content, $md5)
    {
        self::$pages[$this->cacheKey] = [
            'content' => $content,
            'md5' => $md5,
            'modified' => time(),
        ];

        return strlen($content);
    }

    public function read()
    {
        return self::$pages[$this->cacheKey]['content'] ?? false;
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
        return self::$pages[$this->cacheKey]['md5'] ?? false;
    }

    public function shouldCountQuota()
    {
        return false;
    }

    public function getLastModified()
    {
        return self::$pages[$this->cacheKey]['modified'] ?? false;
    }

    public function getSize()
    {
        return $this->exists() ? strlen($this->read()) : false;
    }
}

$html = '<p>kg</p>';

$storage = new DemoMemoryStorage('/demo_api/units.html', [], []);
$storage->write($html, md5($html));

$samePage = new DemoMemoryStorage('/demo_api/units.html', [], []);

echo $samePage->read() . "\n";
echo $samePage->getSize() . "\n";
var_dump($samePage->getMd5() === md5($html));
```

Код выведет:

```text
<p>kg</p>
9
bool(true)
```

## Смотрите также

- [CacheProvider](../cache-provider/index.md)
- [Композитный сайт](../../../../../performance/composite-site.md)
