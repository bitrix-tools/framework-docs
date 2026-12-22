---
title: Добавить значение заголовка Message::withAddedHeader
description: Метод Message::withAddedHeader возвращает копию сообщения, в которой к заголовку добавлено еще одно значение.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Message::withAddedHeader` возвращает копию сообщения с дополнительным значением заголовка. Прежние значения сохраняются.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Message`:

```php
public function withAddedHeader(string $name, $value): MessageInterface
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Имя заголовка |
| value\* | `string`<br>`array` | Значение или массив значений, которые добавляются к существующим |

## Возвращаемое значение

Копия сообщения с добавленным значением. Исходное сообщение не меняется.

## Особенности

- Значения добавляются в конец списка, порядок прежних значений сохраняется.
- Если заголовка не было, метод создает его с переданным значением.
- В отличие от [withHeader](with-header.md) прежние значения не удаляются.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `InvalidArgumentException` | Имя или значение заголовка не проходит проверку коллекции заголовков |

## Примеры

**Пример.** Код добавляет второе значение заголовка в копии:

```php
<?php
use Bitrix\Main\Web\Http\Message;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$message = new Message(['X-Demo' => 'one']);
$other = $message->withAddedHeader('X-Demo', 'two');

echo 'Копия: ', $other->getHeaderLine('X-Demo'), PHP_EOL;
echo 'Оригинал: ', $message->getHeaderLine('X-Demo'), PHP_EOL;
```

Код выведет:

```text
Копия: one,two
Оригинал: one
```

Склейка через запятую без пробела — это работа [getHeaderLine](get-header-line.md).

## Смотрите также

- [Заменить заголовок Message::withHeader](with-header.md)
- [Получить значения заголовка строкой Message::getHeaderLine](get-header-line.md)
