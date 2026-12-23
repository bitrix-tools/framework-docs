---
title: Записать копию страницы AbstractStorage::write
description: Метод AbstractStorage::write записывает копию страницы в хранилище композитного кеша и возвращает ее размер или false.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AbstractStorage::write` записывает копию страницы в хранилище. Если копия уже есть, метод заменяет ее.

Метод `Bitrix\Main\Composite\Page::write` вызывает его, когда композитный сайт сохраняет страницу. В коде приложения вызывайте метод класса `Page`, потому что он обновляет и счетчик размера кеша.

Сигнатура метода в классе `Bitrix\Main\Composite\Data\AbstractStorage`:

```php
abstract public function write($content, $md5)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| content\* | `string` | Задает HTML страницы. Метод `Page::write` добавляет в конец страницы HTML-комментарий с хешем |
| md5\* | `string` | Задает хеш `md5` страницы без комментария |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает `false`, если записать копию не удалось. После успешной записи `FileStorage` и `MemcachedStorage` возвращают размер копии в байтах.

В докблоке базового класса указан тип `bool`, но класс `Page` использует результат как число. Метод `Page::write` вычитает из результата прежний размер и прибавляет разницу к счетчику кеша. Поэтому хранилище, которое [учитывает квоту](should-count-quota.md), должно возвращать число байтов, а не `true`.

## Особенности

- Класс `FileStorage` не сохраняет параметр `md5`. Метод [getMd5](get-md5.md) этого класса ищет хеш в конце самой копии. Чтобы метод нашел хеш, подготовьте содержимое методом `Page::getStoredContent`.
- Класс `FileStorage` пишет во временный файл, переименовывает его и проверяет размер. Если размер не совпал, метод возвращает `false`.
- Класс `MemcachedStorage` сжимает копию, а хеш, время и размер сохраняет отдельной записью. Размер включает и эту запись, поэтому результат не равен длине HTML.

## Примеры

**Пример.** Код записывает копию страницы в файл `/bitrix/html_pages/demo_api/units.html`. Метод `Page::getStoredContent` добавляет к HTML комментарий с хешем. Блок `finally` удаляет копию:

```php
<?php
use Bitrix\Main\Composite\Data\FileStorage;
use Bitrix\Main\Composite\Helper;
use Bitrix\Main\Composite\Page;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$html = '<p>kg</p>';
$md5 = md5($html);
$content = Page::getStoredContent($html, $md5);

$storage = new FileStorage('/demo_api/units.html', [], Helper::getOptions());

try
{
    echo strlen($html) . "\n";
    echo $storage->write($content, $md5) . "\n";
}
finally
{
    $storage->delete();
}
```

Код выведет:

```text
9
48
```

Размер копии больше на 39 байтов — столько занимает комментарий с хешем.

## Смотрите также

- [AbstractStorage::read](read.md)
- [AbstractStorage::getMd5](get-md5.md)
