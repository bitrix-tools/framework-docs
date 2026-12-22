---
title: Создать результат RequestEventResult::__construct
description: Конструктор RequestEventResult::__construct принимает запрос и задает тип результата SUCCESS.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `RequestEventResult::__construct` создает результат обработчика события с готовым запросом. Тип результата конструктор задает сам.

Сигнатура метода в классе `Bitrix\Main\Web\Http\RequestEventResult`:

```php
public function __construct(RequestInterface $request)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| request\* | `RequestInterface` | Запрос, который клиент отправит вместо исходного |

## Возвращаемое значение

Конструктор не возвращает значение.

## Особенности

- Конструктор передает в родительский [EventResult](../../../event-result/index.md) константу `EventResult::SUCCESS`. Параметра типа у конструктора нет, задать `ERROR` или `UNDEFINED` нельзя.
- Конструктор запоминает запрос и не проверяет его. Клиент тоже его не проверяет: схему, хост и запрет частных адресов он проверил у исходного запроса до события. Если обработчик меняет адрес, проверяйте его сами.

## Примеры

**Пример.** Код создает результат и выводит его тип:

```php
<?php
use Bitrix\Main\Web\Http\Request;
use Bitrix\Main\Web\Http\RequestEventResult;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = new Request('GET', new Uri('https://example.ru/api/orders/'));
$result = new RequestEventResult($request);

echo $result->getType();
```

Код выведет `1`.

## Смотрите также

- [RequestEventResult::getRequest](get-request.md)
- [EventResult](../../../event-result/index.md)
