---
title: Создать объект хранилища AbstractStorage::__construct
description: Конструктор AbstractStorage создает хранилище для копии одной страницы композитного кеша по ключу кеша и настройкам.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `AbstractStorage` сохраняет ключ кеша и настройки в защищенных свойствах `cacheKey`, `configuration` и `htmlCacheOptions`. Класс абстрактный, поэтому создавайте объект наследника, например `FileStorage`.

Чтобы получить хранилище по настройкам сайта, вызовите метод `Bitrix\Main\Composite\Page::getStaticHtmlStorage`. Он выбирает класс и создает объект.

Сигнатура метода в классе `Bitrix\Main\Composite\Data\AbstractStorage`:

```php
public function __construct($cacheKey, array $configuration, array $htmlCacheOptions)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| cacheKey\* | `string` | Задает ключ кеша страницы. Метод `Bitrix\Main\Composite\Page::convertUriToPath` строит его из адреса страницы, домена и приватного ключа |
| configuration\* | `array` | Задает настройки хранилища. Метод `Page::getStaticHtmlStorage` передает пустой массив |
| htmlCacheOptions\* | `array` | Задает настройки композитного сайта. Метод `Bitrix\Main\Composite\Helper::getOptions` возвращает эти настройки |

Сигнатура PHP не объявляет тип параметра `cacheKey`. Тип в таблице описывает назначение аргумента.

## Особенности

- Конструктор `FileStorage` не создает файл. Файл появляется после вызова [write](write.md).
- Конструктор `MemcachedStorage` получает общее для всех объектов соединение с Memcached. Он берет адрес сервера из ключей `MEMCACHED_HOST` и `MEMCACHED_PORT` параметра `htmlCacheOptions`. Если ключ `STORAGE` равен `memcached_cluster`, конструктор берет адреса серверов из настроек модуля `cluster`.

## Примеры

**Пример.** Код строит ключ кеша для страницы `/units/` и создает файловое хранилище. Код не записывает копию, поэтому метод `exists` возвращает `false`:

```php
<?php
use Bitrix\Main\Composite\Data\FileStorage;
use Bitrix\Main\Composite\Helper;
use Bitrix\Main\Composite\Page;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$cacheKey = Page::convertUriToPath('/units/', 'demo-api.example.ru');
echo $cacheKey . "\n";

$storage = new FileStorage($cacheKey, [], Helper::getOptions());
var_dump($storage->exists());
```

Код выведет:

```text
/demo-api.example.ru/units/index@.html
bool(false)
```

## Смотрите также

- [Готовые хранилища](index.md#implementations)
- [AbstractStorage::write](write.md)
