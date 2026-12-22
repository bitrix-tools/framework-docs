---
title: Отклонить обещание Promise::reject
description: Метод Promise::reject переводит обещание в состояние rejected, записывает исключение и вызывает обработчики отказа по порядку.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Promise::reject` переводит обещание в состояние «отказ» и передает обработчикам исключение. Метод вызывает HTTP-клиент, прикладной код его не вызывает.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Promise`:

```php
public function reject(ClientException $exception): void
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| exception\* | `ClientException` | Исключение, которое описывает отказ |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод записывает состояние `rejected` и исключение, затем вызывает обработчики отказа в порядке регистрации и удаляет их из списка.
- Результат обработчика становится новым исключением обещания. Если обработчик выбросил `ClientException`, метод записывает его. Состояние остается `rejected` при любом результате.
- Обработчик должен вернуть объект `ClientException` или выбросить его. Если вернуть `null`, [wait](wait.md) завершится ошибкой PHP, а результат другого типа вызовет `TypeError`.
- Исключение из обещания выбрасывает [wait](wait.md) при `unwrap` = `true`.
- Вручную метод не вызывают: его вызывает клиент, когда запрос завершился отказом.

## Примеры

**Пример.** Код отклоняет обещание и выводит сообщение обработчика:

```php
<?php
use Bitrix\Main\Web\Http\ClientException;
use Bitrix\Main\Web\Http\Promise;
use Bitrix\Main\Web\Http\Queue;
use Bitrix\Main\Web\Http\Request;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoQueue extends Queue
{
    public function wait(?Promise $targetPromise = null): array
    {
        return [];
    }
}

class DemoPromise extends Promise
{
    public function getHandler()
    {
        return $this->handler;
    }
}

$request = new Request('GET', new Uri('https://example.ru/api/orders/'));
$promise = new DemoPromise(new stdClass(), new DemoQueue());
$promise->then(null, function ($exception) {
    echo 'Отказ: ' . $exception->getMessage() . PHP_EOL;
    return $exception;
});

$promise->reject(new ClientException($request, 'Демонстрационный отказ'));
echo $promise->getState();
```

Код выведет:

```text
Отказ: Демонстрационный отказ
rejected
```

## Смотрите также

- [Promise::fulfill](fulfill.md)
- [Promise::wait](wait.md)
