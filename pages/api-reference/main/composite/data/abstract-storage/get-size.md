---
title: Получить размер копии AbstractStorage::getSize
description: Метод AbstractStorage::getSize возвращает размер копии страницы в композитном кеше в байтах.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AbstractStorage::getSize` возвращает размер копии страницы. Метод `Bitrix\Main\Composite\Page::getSize` вызывает его.

Перед записью новой копии класс `Page` получает этим методом размер прежней, чтобы изменить счетчик размера кеша на разницу. Затем композитный сайт сохраняет размер новой копии в списке страниц административного раздела.

Сигнатура метода в классе `Bitrix\Main\Composite\Data\AbstractStorage`:

```php
abstract public function getSize()
```

## Возвращаемое значение

Метод возвращает размер в байтах. Если копии нет, метод возвращает `false`.

Класс `FileStorage` возвращает размер файла. Класс `MemcachedStorage` возвращает размер сжатой копии вместе с ее свойствами. Если в настройках композитного сайта ключ `MEMCACHE_COMPRESSION` равен `N`, класс не сжимает копию.

## Примеры

**Пример.** Код записывает копию страницы в файл `/bitrix/html_pages/demo_api/units.html` и выводит ее размер. Блок `finally` удаляет копию:

```php
<?php
use Bitrix\Main\Composite\Data\FileStorage;
use Bitrix\Main\Composite\Helper;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$html = '<p>kg</p>';
$storage = new FileStorage('/demo_api/units.html', [], Helper::getOptions());

var_dump($storage->getSize());

try
{
    $storage->write($html, md5($html));

    var_dump($storage->getSize());
}
finally
{
    $storage->delete();
}
```

Код выведет:

```text
bool(false)
int(9)
```

## Смотрите также

- [AbstractStorage::shouldCountQuota](should-count-quota.md)
- [AbstractStorage::delete](delete.md)
