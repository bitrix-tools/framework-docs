---
title: Прочитать фрагмент потока Stream::read
description: Метод Stream::read читает заданное число байт с текущей позиции и возвращает строку.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Stream::read` читает заданное число байт с текущей позиции.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Stream`:

```php
public function read(int $length): string
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| length\* | `int` | Сколько байт прочитать |

## Возвращаемое значение

Метод возвращает прочитанную строку. Если данных меньше, чем запрошено, возвращается остаток. В конце потока метод возвращает пустую строку.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\RuntimeException` | У объекта нет ресурса, например после [close](close.md) или [detach](detach.md). Сообщение — `No resource available, cannot read.` |
| `\RuntimeException` | Поток открыт только на запись. Сообщение — `Stream is not readable.` |
| `\RuntimeException` | Функция `fread` завершилась ошибкой. Сообщение — `Error reading stream.` |

## Особенности

- Метод считает байты, а не символы. Запрос на четыре байта вернет две буквы кириллицы. Запрос на нечетное число байт разрежет символ: строка окажется не в UTF-8.
- Метод читает с текущей позиции и не перематывает поток. Перед чтением с начала вызовите [rewind](rewind.md).
- После чтения позиция сдвигается на число прочитанных байт, поэтому [tell](tell.md) показывает новую позицию.

## Примеры

**Пример.** Код читает четыре байта с начала потока:

```php
<?php
use Bitrix\Main\Web\Http\Stream;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$stream = new Stream('php://temp', 'r+');
$stream->write('Заказ №42 принят');
$stream->rewind();

var_dump($stream->read(4));
var_dump($stream->tell());
```

Код выведет:

```text
string(4) "За"
int(4)
```

## Смотрите также

- [Stream::getContents](get-contents.md)
- [Stream::tell](tell.md)
- [Stream::isReadable](is-readable.md)
