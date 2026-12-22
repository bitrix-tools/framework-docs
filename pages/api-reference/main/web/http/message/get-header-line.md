---
title: Получить значения заголовка строкой Message::getHeaderLine
description: Метод Message::getHeaderLine склеивает значения заголовка через запятую без пробела и возвращает пустую строку, если заголовка нет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Message::getHeaderLine` возвращает значения заголовка одной строкой через запятую.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Message`:

```php
public function getHeaderLine(string $name): string
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Имя заголовка |

## Возвращаемое значение

Строка со значениями через запятую. Для отсутствующего заголовка — пустая строка.

## Особенности

- Значения склеиваются запятой **без пробела**: `one,two`, а не `one, two`.
- Пробел после запятой допустим в HTTP, но метод его не добавляет. Если формат нужен с пробелом, соберите строку сами по массиву из [getHeader](get-header.md).
- Имя сравнивается без учета регистра.

## Примеры

**Пример.** Код выводит строку для двух значений, для одного значения и для отсутствующего заголовка:

```php
<?php
use Bitrix\Main\Web\Http\Message;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$message = new Message(['X-Demo' => ['one', 'two'], 'X-One' => 'single']);

echo 'Два значения: ', $message->getHeaderLine('x-demo'), PHP_EOL;
echo 'Одно значение: ', $message->getHeaderLine('X-One'), PHP_EOL;
echo 'Нет заголовка: ', var_export($message->getHeaderLine('X-Other'), true), PHP_EOL;
```

Код выведет:

```text
Два значения: one,two
Одно значение: single
Нет заголовка: ''
```

## Смотрите также

- [Получить значения заголовка Message::getHeader](get-header.md)
- [HttpHeaders — коллекция заголовков HTTP](../../http-headers/index.md)
