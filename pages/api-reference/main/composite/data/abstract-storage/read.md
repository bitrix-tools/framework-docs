---
title: Прочитать копию страницы AbstractStorage::read
description: Метод AbstractStorage::read возвращает копию страницы из хранилища композитного кеша или false, если копии нет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AbstractStorage::read` возвращает копию страницы из хранилища. Метод `Bitrix\Main\Composite\Page::read` вызывает его.

Композитный сайт читает копию этим методом для отладки. Он записывает прежнюю версию страницы в журнал отладки и показывает сохраненную копию в административном разделе. Другой класс, `Bitrix\Main\Composite\Responder`, отдает копию посетителям.

Сигнатура метода в классе `Bitrix\Main\Composite\Data\AbstractStorage`:

```php
abstract public function read()
```

## Возвращаемое значение

Метод возвращает строку с HTML страницы. Если копии нет или прочитать ее не удалось, метод возвращает `false`.

Класс `Page` сохраняет страницу вместе с HTML-комментарием, который содержит хеш. Метод `read` возвращает копию вместе с этим комментарием.

## Примеры

**Пример.** Код записывает копию страницы в файл `/bitrix/html_pages/demo_api/units.html`, читает ее и удаляет в блоке `finally`. После удаления метод возвращает `false`:

```php
<?php
use Bitrix\Main\Composite\Data\FileStorage;
use Bitrix\Main\Composite\Helper;
use Bitrix\Main\Composite\Page;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$html = '<p>kg</p>';
$storage = new FileStorage('/demo_api/units.html', [], Helper::getOptions());

try
{
    $storage->write(Page::getStoredContent($html, md5($html)), md5($html));

    echo $storage->read() . "\n";
}
finally
{
    $storage->delete();
}

var_dump($storage->read());
```

Код выведет:

```text
<p>kg</p><!--49306e61802e56b4580de865f81a1748-->
bool(false)
```

## Смотрите также

- [AbstractStorage::write](write.md)
- [AbstractStorage::exists](exists.md)
- [Как выполнить отладку композитного сайта](../../../../../performance/composite-site.md#debugging)
