---
title: Отправить сообщение в очередь AbstractMessage::send
description: Метод AbstractMessage::send сохраняет сообщение в брокер очереди с параметрами обработки — задержкой и идентификатором объекта.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AbstractMessage::send` сохраняет сообщение в брокер очереди. Обработчик очереди получит сообщение позже, когда воркер запустит обработку очереди.

Сигнатура метода в классе `Bitrix\Main\Messenger\Entity\AbstractMessage`:

```php
public function send(string $queueId, array $params = []): void
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| queueId\* | `string` | Задает имя очереди — ключ массива `queues` в секции `messenger` файла `.settings.php` модуля или глобального файла `/bitrix/.settings.php` |
| params | `array` | Задает параметры обработки — объекты классов, которые реализуют интерфейс `ProcessingParamInterface`, например [DelayParam](../processing-param/delay-param/index.md) и [ItemIdParam](../processing-param/item-id-param/index.md). По умолчанию — пустой массив |

## Возвращаемое значение

Метод ничего не возвращает.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\Config\ConfigurationException` | Очередь `queueId` не описана в конфигурации, брокер очереди не настроен или в секции `messenger` любого установленного модуля есть ошибка, например очередь без параметра `handler` |
| `Bitrix\Main\ArgumentException` | Элемент массива `params` не реализует интерфейс `ProcessingParamInterface` или в `retry_strategy` очереди задано отрицательное `max_retries` |
| `Bitrix\Main\LoaderException` | В параметре `module` брокера очереди указано некорректное имя модуля |
| `Bitrix\Main\Messenger\Internals\Exception\Broker\SendFailedException` | Брокер не сохранил сообщение после повторных попыток |

## Особенности

Обработчик получает объект, который метод [createFromData](create-from-data.md) восстановил из результата [jsonSerialize](json-serialize.md). Данные сообщения проходят через JSON, поэтому передавайте в сообщении значения, которые переживают такое преобразование.

## Примеры

**Пример.** Код отправляет сообщение `UnitMessage` в очередь `units_queue` из секции `messenger` в файле `.settings.php` модуля. Параметр `DelayParam` откладывает обработку на десять минут, а `ItemIdParam` помечает сообщение идентификатором `unit-42`:

```php
<?php
use Bitrix\Main\Messenger\Entity\AbstractMessage;
use Bitrix\Main\Messenger\Entity\ProcessingParam\DelayParam;
use Bitrix\Main\Messenger\Entity\ProcessingParam\ItemIdParam;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class UnitMessage extends AbstractMessage
{
    public function __construct(
        public readonly string $code,
        public readonly int $precision,
    )
    {
    }
}

$message = new UnitMessage('kg', 3);
$message->send('units_queue', [
    new DelayParam(600),
    new ItemIdParam('unit-42'),
]);
```

В рабочем коде объявляйте класс сообщения в модуле, как на странице [AbstractMessage](index.md). Обработчик восстанавливает объект по имени класса, и класс, объявленный в скрипте, обработчик не найдет.

**Пример.** Код отправляет сообщение в очередь, которой нет в конфигурации, и выводит текст исключения:

```php
<?php
use Bitrix\Main\Config\ConfigurationException;
use Bitrix\Main\Messenger\Entity\AbstractMessage;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class UnitMessage extends AbstractMessage
{
    public function __construct(
        public readonly string $code,
    )
    {
    }
}

try
{
    (new UnitMessage('kg'))->send('unknown_queue');
}
catch (ConfigurationException $exception)
{
    echo $exception->getMessage();
}
```

Код выведет `Queue "unknown_queue" was not configured`.

## Смотрите также

- [AbstractMessage::jsonSerialize](json-serialize.md)
- [DelayParam](../processing-param/delay-param/index.md)
- [ItemIdParam](../processing-param/item-id-param/index.md)
- [Очереди сообщений](../../../../../framework/messenger.md)
