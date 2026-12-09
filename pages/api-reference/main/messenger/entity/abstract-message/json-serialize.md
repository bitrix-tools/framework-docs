---
title: Получить данные сообщения для JSON AbstractMessage::jsonSerialize
description: Метод AbstractMessage::jsonSerialize возвращает публичные свойства сообщения массивом, который брокер сохраняет в JSON.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AbstractMessage::jsonSerialize` возвращает публичные свойства сообщения массивом. Этот массив в формате JSON сохраняется в очереди вместе с сообщением. Класс реализует интерфейс `\JsonSerializable`, поэтому функция `json_encode` вызывает метод для объекта сообщения.

Сигнатура метода в классе `Bitrix\Main\Messenger\Entity\AbstractMessage`:

```php
public function jsonSerialize(): mixed
```

## Возвращаемое значение

Метод возвращает массив. Ключи массива — имена публичных свойств объекта, значения — текущие значения свойств. Защищенные и закрытые свойства в массив не попадают.

## Особенности

- В массив попадают все публичные свойства, в том числе те, которых нет среди параметров конструктора. Метод [createFromData](create-from-data.md) такие свойства при восстановлении не заполняет, если у класса есть конструктор.
- Метод не преобразует значения свойств. Если свойство хранит объект или перечисление, восстановите значение в переопределенном методе [createFromData](create-from-data.md).

## Примеры

**Пример.** Код кодирует сообщение `UnitMessage` в JSON. Защищенное свойство `source` в результат не попадает:

```php
<?php
use Bitrix\Main\Messenger\Entity\AbstractMessage;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class UnitMessage extends AbstractMessage
{
    protected string $source = 'import';

    public function __construct(
        public readonly string $code,
        public readonly int $precision,
    )
    {
    }
}

echo json_encode(new UnitMessage('kg', 3));
```

Код выведет `{"code":"kg","precision":3}`.

**Пример.** Класс `UnitMessage` убирает из данных свойство `comment`, если оно не задано. Переопределенный метод берет массив родительского метода и удаляет из него ключ:

```php
<?php
use Bitrix\Main\Messenger\Entity\AbstractMessage;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class UnitMessage extends AbstractMessage
{
    public function __construct(
        public readonly string $code,
        public readonly ?string $comment = null,
    )
    {
    }

    public function jsonSerialize(): mixed
    {
        $data = parent::jsonSerialize();
        if ($this->comment === null)
        {
            unset($data['comment']);
        }

        return $data;
    }
}

echo json_encode(new UnitMessage('kg'));
```

Код выведет `{"code":"kg"}`.

## Смотрите также

- [AbstractMessage::createFromData](create-from-data.md)
- [AbstractMessage::send](send.md)
