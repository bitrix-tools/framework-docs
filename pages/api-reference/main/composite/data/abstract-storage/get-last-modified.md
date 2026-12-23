---
title: Получить время изменения копии AbstractStorage::getLastModified
description: Метод AbstractStorage::getLastModified возвращает время последнего изменения копии страницы в композитном кеше.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AbstractStorage::getLastModified` возвращает время, когда хранилище последний раз записало копию страницы. Метод `Bitrix\Main\Composite\Page::getLastModified` вызывает его.

Композитный сайт использует это время в стандартном режиме с задержкой перезаписи. Пока с момента записи не прошла задержка, система не перезаписывает копию, даже если страница изменилась. Подробнее — в разделе [Режим перезаписи кеша](../../../../../performance/composite-site.md#cache-rewrite-mode).

Сигнатура метода в классе `Bitrix\Main\Composite\Data\AbstractStorage`:

```php
abstract public function getLastModified()
```

## Возвращаемое значение

Метод возвращает время в секундах Unix. Если копии нет, метод возвращает `false`.

Класс `FileStorage` возвращает время изменения файла, а класс `MemcachedStorage` — время, которое сохранил при записи.

## Примеры

**Пример.** Код записывает копию страницы в файл `/bitrix/html_pages/demo_api/units.html` и проверяет, что хранилище обновило ее меньше минуты назад. Блок `finally` удаляет копию:

```php
<?php
use Bitrix\Main\Composite\Data\FileStorage;
use Bitrix\Main\Composite\Helper;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$html = '<p>kg</p>';
$storage = new FileStorage('/demo_api/units.html', [], Helper::getOptions());

var_dump($storage->getLastModified());

try
{
    $storage->write($html, md5($html));

    var_dump(time() - $storage->getLastModified() < 60);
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

Первый вызов вернул `false`, потому что копии еще не было.

## Смотрите также

- [AbstractStorage::exists](exists.md)
- [AbstractStorage::getMd5](get-md5.md)
