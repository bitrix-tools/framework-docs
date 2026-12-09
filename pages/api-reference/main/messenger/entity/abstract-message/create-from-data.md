---
title: Создать сообщение из сохраненных данных AbstractMessage::createFromData
description: Статический метод AbstractMessage::createFromData создает объект сообщения из массива данных — через конструктор или заполнением публичных свойств.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AbstractMessage::createFromData` создает объект сообщения из массива данных. Ядро вызывает метод перед обработкой и передает в него данные, которые вернул метод [jsonSerialize](json-serialize.md) при отправке.

Сигнатура метода в классе `Bitrix\Main\Messenger\Entity\AbstractMessage`:

```php
public static function createFromData(array $data): MessageInterface
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| data\* | `array` | Задает данные сообщения. Ключи — имена параметров конструктора или публичных свойств класса |

## Возвращаемое значение

Метод возвращает объект того класса, через который его вызвали. Например, `UnitMessage::createFromData()` возвращает объект `UnitMessage`. В сигнатуре тип результата — `Bitrix\Main\Messenger\Entity\MessageInterface`.

## Особенности

- Если у класса есть конструктор, метод передает в него значения из `data` по именам параметров. Ключи, которых нет среди параметров, метод пропускает. Публичные свойства, которые не входят в параметры конструктора, метод не заполняет.
- Для параметра конструктора без ключа в `data` метод передает `null`, а не значение по умолчанию из сигнатуры. Если тип параметра не допускает `null`, PHP выбрасывает `TypeError`.
- Метод передает значения в конструктор без преобразования. Если параметр ждет объект или перечисление, а в данных лежит строка или массив, PHP выбрасывает `TypeError`. Для таких параметров переопределите метод в своем классе.
- Если конструктора у класса нет, метод создает объект без вызова конструктора и записывает в публичные свойства значения ключей с теми же именами.

## Примеры

**Пример.** Класс `UnitMessage` объявляет параметр `precision` со значением по умолчанию `2`. В данных нет ключа `precision`, поэтому метод передает в конструктор `null`:

```php
<?php
use Bitrix\Main\Messenger\Entity\AbstractMessage;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class UnitMessage extends AbstractMessage
{
    public function __construct(
        public readonly string $code,
        public readonly ?int $precision = 2,
    )
    {
    }
}

$message = UnitMessage::createFromData(['code' => 'kg']);

var_dump($message->precision);
```

Код выведет `NULL`.

**Пример.** Сообщение `StatusMessage` передает статус документа перечислением `DocumentStatus`. Функция `json_encode` кодирует перечисление строкой `done`, а переопределенный `createFromData` превращает строку обратно в перечисление:

```php
<?php
use Bitrix\Main\Messenger\Entity\AbstractMessage;
use Bitrix\Main\Messenger\Entity\MessageInterface;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

enum DocumentStatus: string
{
    case Draft = 'draft';
    case Done = 'done';
}

final class StatusMessage extends AbstractMessage
{
    public function __construct(
        public readonly DocumentStatus $status,
    )
    {
    }

    public static function createFromData(array $data): MessageInterface
    {
        return new static(DocumentStatus::from($data['status']));
    }
}

$data = json_decode(json_encode(new StatusMessage(DocumentStatus::Done)), true);
$message = StatusMessage::createFromData($data);

echo $message->status->name;
```

Код выведет `Done`. Без переопределения метод передал бы в конструктор строку `done`, и PHP выбросил бы `TypeError`.

## Смотрите также

- [AbstractMessage::jsonSerialize](json-serialize.md)
- [AbstractMessage::send](send.md)
