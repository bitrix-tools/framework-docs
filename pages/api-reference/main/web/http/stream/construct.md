---
title: Создать поток Stream::__construct
description: Конструктор Stream создает поток PSR-7 из ресурса PHP, другого потока или адреса файла. Для недопустимого аргумента бросает ArgumentException.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `Stream::__construct` создает поток поверх ресурса PHP. Поток передают как тело [Request](../request/index.md) и [Response](../response/index.md), а также в [HttpClient::query](../../http-client/query.md) и [HttpClient::setOutputStream](../../http-client/set-output-stream.md).

Сигнатура метода в классе `Bitrix\Main\Web\Http\Stream`:

```php
public function __construct($stream, $mode = 'r')
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| stream\* | `resource`, `Bitrix\Main\Web\Http\Stream` или `string` | Ресурс PHP, другой поток или адрес для `fopen`. Другой поток конструктор не копирует: новый объект работает с тем же ресурсом |
| mode | `string` | Режим открытия файла для адреса в первом параметре. По умолчанию — `r`, только чтение. Для ресурса и потока режим не применяется |

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\ArgumentException` | Первый аргумент не ресурс, не поток и не строка. Сообщение — `Stream must be a Stream object, a string identifier, or a resource.` |

## Особенности

- Если `fopen` не открыл файл, конструктор исключение не бросает: PHP выдает предупреждение, а объект создается. Первый же вызов, который обращается к ресурсу, например [getSize](get-size.md), завершается ошибкой `\TypeError`.
- Поток, созданный из другого потока, использует его ресурс. Закрытие одного потока закрывает ресурс и для второго: методы второго потока после этого завершаются ошибкой `\TypeError`.
- Режим по умолчанию `r` открывает файл только для чтения. Чтобы писать в файл, укажите режим явно, например `r+`.

## Примеры

**Пример.** Код создает потоки из адреса файла, из ресурса и из другого потока:

```php
<?php
use Bitrix\Main\Web\Http\Stream;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = sys_get_temp_dir() . '/demo_stream_construct.txt';
file_put_contents($file, 'Заказ №42 принят');

$fromPath = new Stream($file, 'r');
$fromResource = new Stream(fopen('php://temp', 'r+'));
$shared = new Stream($fromPath);

echo $fromPath->getSize() . ' ' . $fromResource->getSize() . ' ' . $shared->getSize() . PHP_EOL;

$shared->close();

try
{
    $fromPath->getSize();
}
catch (\TypeError $error)
{
    echo $error->getMessage();
}

unlink($file);
```

Код выведет:

```text
29 0 29
fstat(): supplied resource is not a valid stream resource
```

Третий поток делит ресурс с первым, поэтому закрытие третьего сделало ресурс недоступным для первого.

**Пример.** Код передает в конструктор число и получает исключение:

```php
<?php
use Bitrix\Main\Web\Http\Stream;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

try
{
    new Stream(42);
}
catch (\Bitrix\Main\ArgumentException $error)
{
    echo $error->getMessage();
}
```

Код выведет `Stream must be a Stream object, a string identifier, or a resource.`

## Смотрите также

- [Stream::close](close.md)
- [Stream::detach](detach.md)
- [Stream::getSize](get-size.md)
