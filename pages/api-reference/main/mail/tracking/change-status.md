---
title: Передать статус отправки Tracking::changeStatus
description: Метод Tracking::changeStatus отправляет модулю событие OnMailEventMailChangeStatus с объектом Callback\Result. Модуль обновляет статус отправки письма.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Tracking::changeStatus` передает модулю результат отправки письма. Модуль обновляет статус в своем обработчике события.

Сигнатура метода в классе `Bitrix\Main\Mail\Tracking`:

```php
public static function changeStatus(Callback\Result $callbackResult)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| callbackResult\* | `Callback\Result` | Результат отправки с идентификатором модуля, адресом получателя и признаком ошибки |

## Возвращаемое значение

`true`, если событие отправлено и ни один обработчик не вернул результат с типом `ERROR`. Метод возвращает `false`, если хотя бы один обработчик вернул результат с типом `ERROR`.

## Особенности

Фильтр события метод строит из идентификатора модуля объекта `Callback\Result`. Если идентификатор не задан, событие получают все модули.

Метод `Callback\Result::sendEvent` вызывает `changeStatus` и возвращает его результат.

## Примеры

**Пример.** Код передает модулю `demo` результат отправки с ошибкой доставки:

```php
<?php
use Bitrix\Main\Mail\Callback\Result;
use Bitrix\Main\Mail\Tracking;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = (new Result())
    ->setModuleId('demo')
    ->setEmail('demo@example.ru')
    ->setError(true)
    ->setMessage('550 Mailbox not found');

echo Tracking::changeStatus($result) ? 'true' : 'false';
```

Код выведет `true`.

## Смотрите также

- [click](click.md)
- [read](read.md)
