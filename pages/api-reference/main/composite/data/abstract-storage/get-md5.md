---
title: Получить хеш копии AbstractStorage::getMd5
description: Метод AbstractStorage::getMd5 возвращает хеш md5 копии страницы. По нему композитный сайт определяет, изменилась ли страница.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AbstractStorage::getMd5` возвращает хеш копии страницы. Метод `Bitrix\Main\Composite\Page::getMd5` вызывает его.

Композитный сайт сравнивает этот хеш с хешем страницы, которую только что построил. Если хеши различаются, система перезаписывает копию. Режим перезаписи может отложить это действие. Подробнее — в разделе [Режим перезаписи кеша](../../../../../performance/composite-site.md#cache-rewrite-mode).

Сигнатура метода в классе `Bitrix\Main\Composite\Data\AbstractStorage`:

```php
abstract public function getMd5()
```

## Возвращаемое значение

Метод возвращает строку из 32 символов. Если копии или хеша нет, метод возвращает `false`.

## Особенности

- Метод возвращает хеш, который сохранили при записи, а не считает его заново.
- Класс `FileStorage` читает файл целиком и ищет хеш в HTML-комментарии в конце копии. Метод `Page::getStoredContent` добавляет этот комментарий. Если записать HTML без комментария, `getMd5` возвращает `false`.
- Класс `MemcachedStorage` берет хеш из параметра `md5` метода [write](write.md).

## Примеры

**Пример.** Код записывает страницу в файл `/bitrix/html_pages/demo_api/units.html` дважды — без комментария с хешем и с ним. Блок `finally` удаляет копию:

```php
<?php
use Bitrix\Main\Composite\Data\FileStorage;
use Bitrix\Main\Composite\Helper;
use Bitrix\Main\Composite\Page;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$html = '<p>kg</p>';
$md5 = md5($html);
$storage = new FileStorage('/demo_api/units.html', [], Helper::getOptions());

try
{
    $storage->write($html, $md5);
    var_dump($storage->getMd5());

    $storage->write(Page::getStoredContent($html, $md5), $md5);
    var_dump($storage->getMd5() === $md5);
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

- [AbstractStorage::write](write.md)
- [AbstractStorage::getLastModified](get-last-modified.md)
