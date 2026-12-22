---
title: Выполнить обещание Promise::fulfill
description: Метод Promise::fulfill переводит обещание в состояние fulfilled, записывает ответ и вызывает обработчики по порядку.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Promise::fulfill` переводит обещание в состояние «выполнено» и передает обработчикам ответ. Метод вызывает HTTP-клиент, прикладной код его не вызывает.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Promise`:

```php
public function fulfill(ResponseInterface $response): void
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| response\* | `ResponseInterface` | Ответ на запрос |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод записывает состояние `fulfilled` и ответ, затем вызывает обработчики ответа в порядке регистрации и удаляет их из списка.
- Если обработчик вернул объект `ResponseInterface`, он заменяет ответ обещания. Результат другого типа метод не использует.
- Метод не проверяет текущее состояние. Повторный вызов заменит ответ и состояние, но уже вызванные обработчики снова не выполнит.
- Вручную метод не вызывают: его вызывает клиент, когда запрос завершился. Иначе [wait](wait.md) вернет ответ, которого не было.

## Примеры

**Пример.** Код выполняет обещание и выводит ответ в обработчике:

```php
<?php
use Bitrix\Main\Web\Http\Promise;
use Bitrix\Main\Web\Http\Queue;
use Bitrix\Main\Web\Http\Response;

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

$promise = new DemoPromise(new stdClass(), new DemoQueue());
$promise->then(function ($response) {
    echo 'Ответ ' . $response->getStatusCode() . PHP_EOL;
});

$promise->fulfill(new Response(200));
echo $promise->getState();
```

Код выведет:

```text
Ответ 200
fulfilled
```

## Смотрите также

- [Promise::reject](reject.md)
- [Promise::then](then.md)
