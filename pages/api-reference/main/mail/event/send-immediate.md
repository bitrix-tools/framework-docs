---
title: Отправить письма сразу Event::sendImmediate
description: Метод Event::sendImmediate формирует и отправляет письма по почтовому событию в текущем запросе. Событие в очередь не записывается, метод возвращает код результата отправки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Event::sendImmediate` формирует и отправляет письма по почтовому событию в текущем запросе. Событие в очередь не записывается. В классическом API то же действие выполняет метод `SendImmediate` класса `CEvent`.

Сигнатура метода в классе `Bitrix\Main\Mail\Event`:

```php
public static function sendImmediate(
    array $data,
    ?Sender\Identity $senderIdentity = null,
    ?Context $context = null,
)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| data\* | `array` | Параметры события. Ключи перечислены в разделе [Параметры события](index.md#parametry-sobytiya) |
| senderIdentity | `Sender\Identity` | Отправитель письма. Объект `Bitrix\Main\Mail\Sender\Identity`. По умолчанию — `null` |
| context | `Context` | Контекст отправки, объект [Context](../context/index.md). По умолчанию — `null` |

## Возвращаемое значение

Метод возвращает строку с кодом результата. Значения совпадают с константами класса [Event](index.md#konstanty) и с полем `SUCCESS_EXEC` записи очереди.

| Код | Константа | Когда возвращается |
| --- | --- | --- |
| `N` | `SEND_RESULT_NONE` | Отправку отменил обработчик `OnBeforeEventAdd` |
| `Y` | `SEND_RESULT_SUCCESS` | Все письма отправлены |
| `P` | `SEND_RESULT_PARTLY` | Отправлена часть писем |
| `F` | `SEND_RESULT_ERROR` | Ни одно письмо не отправлено |
| `0` | `SEND_RESULT_TEMPLATE_NOT_FOUND` | Активных шаблонов нет или сайт из `LID` не найден |

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\ArgumentTypeException` | Ключ `FIELDS` передан и не является массивом |

## Особенности

Метод передает параметры события в [handleEvent](handle-event.md) с пустым идентификатором записи в очереди, поэтому шаблоны ищутся без ограничения по записи. Дальше отправка идет тем же путем, что и при обработке очереди.

Отмену метод обрабатывает иначе, чем [send](send.md). Если обработчик `OnBeforeEventAdd` вернул `false`, метод не формирует письма и возвращает `SEND_RESULT_NONE`.

Отправитель и контекст действуют только в этом вызове. Очередь не хранит ни отправителя, ни контекст, поэтому при отправке через [send](send.md) письмо уходит с настройками по умолчанию.

Классический метод `SendImmediate` возвращает `false` вместо кода `SEND_RESULT_NONE`.

## Примеры

**Пример.** Код отправляет событие для типа без шаблонов и выводит код результата:

```php
<?php
use Bitrix\Main\Mail\Event;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$status = Event::sendImmediate([
    'EVENT_NAME' => 'DEMO_ORDER',
    'LID' => 's1',
    'C_FIELDS' => [
        'ORDER_ID' => '42',
        'EMAIL' => 'demo@example.ru',
    ],
]);

echo $status . PHP_EOL;
echo $status === '0'
    ? 'Активных шаблонов нет'
    : 'Шаблоны найдены';
echo PHP_EOL;
```

Код выведет:

```text
0
Активных шаблонов нет
```

## Смотрите также

- [Event::handleEvent](handle-event.md)
- [Event::send](send.md)
- [Context](../context/index.md)
- [Event](index.md)
