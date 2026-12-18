---
title: Проверить, нужно ли отправлять ответ GridResponse::isSendable
description: Метод Grid\GridResponse::isSendable проверяет, есть ли в ответе грида сообщения или данные для отправки клиенту.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `GridResponse::isSendable` проверяет, есть ли в ответе что отправить клиенту. Метод [Grid::processRequest](../grid/process-request.md) вызывает [send](send.md), только если `isSendable` вернул `true`.

Сигнатура метода в интерфейсе `Bitrix\Main\Grid\GridResponse`:

```php
public function isSendable(): bool;
```

## Возвращаемое значение

Метод возвращает `true`, если ответ можно отправить, иначе `false`.

В классе `Bitrix\Main\Grid\UI\GridResponse` метод возвращает `true`, если в ответе есть хотя бы одно сообщение или непустые данные. Если фабрика [GridResponseFactory](../ui/response/grid-response-factory/index.md) создала ответ из `Result` без ошибок и без данных, ответ пустой и метод возвращает `false`.

## Особенности

Если ответ пустой, метод `Grid::processRequest` не отправляет его, но и не обрабатывает следующие действия. Например, если действие панели вернуло пустой `Result`, грид не ищет действие строки и страница продолжает работу.

## Примеры

**Пример.** Код создает ответы из двух результатов действия — пустого и с данными — и проверяет их:

```php
<?php
use Bitrix\Main\Grid\UI\Response\GridResponseFactory;
use Bitrix\Main\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$factory = new GridResponseFactory();

$emptyResponse = $factory->createFromResult(new Result());
$dataResponse = $factory->createFromResult(
    (new Result())->setData(['count' => 2])
);

var_dump($emptyResponse->isSendable());
var_dump($dataResponse->isSendable());
```

Код выведет `bool(false)` и `bool(true)`.

## Смотрите также

- [GridResponse::send](send.md)
- [GridResponseFactory::createFromResult](../ui/response/grid-response-factory/create-from-result.md)
