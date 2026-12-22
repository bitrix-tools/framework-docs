---
title: Заменить заголовок Message::withHeader
description: Метод Message::withHeader возвращает копию сообщения, в которой заголовок заменен или добавлен, а исходное сообщение остается прежним.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Message::withHeader` возвращает копию сообщения с новым значением заголовка. Прежние значения заголовка отбрасываются.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Message`:

```php
public function withHeader(string $name, $value): MessageInterface
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Имя заголовка |
| value\* | `string`<br>`array` | Значение или массив значений |

## Возвращаемое значение

Копия сообщения с замененным заголовком. Исходное сообщение не меняется.

## Особенности

- Замена выполняется в коллекции заголовков копии: имя удаляется, затем добавляется с новым значением.
- Регистр имени в копии будет тем, что передан в метод.
- Неверное имя или значение бросает `InvalidArgumentException` из коллекции заголовков.
- Если заголовка не было, метод его добавляет.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `InvalidArgumentException` | Имя или значение заголовка не проходит проверку коллекции заголовков |

## Примеры

**Пример.** Код заменяет заголовок в копии и проверяет оригинал:

```php
<?php
use Bitrix\Main\Web\Http\Message;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$message = new Message(['X-Demo' => ['one', 'two']]);
$other = $message->withHeader('x-demo', 'three');

echo 'Копия: ', $other->getHeaderLine('X-Demo'), PHP_EOL;
echo 'Оригинал: ', $message->getHeaderLine('X-Demo'), PHP_EOL;
echo 'Тот же объект: ', $other === $message ? 'да' : 'нет', PHP_EOL;
```

Код выведет:

```text
Копия: three
Оригинал: one,two
Тот же объект: нет
```

## Смотрите также

- [Добавить значение заголовка Message::withAddedHeader](with-added-header.md)
- [Удалить заголовок Message::withoutHeader](without-header.md)
- [Копирование сообщения](index.md#copying)
