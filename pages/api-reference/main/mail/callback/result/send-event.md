---
title: Отправить событие о смене статуса Result::sendEvent
description: Метод Result::sendEvent передает результат в Tracking::changeStatus, который отправляет событие OnMailEventMailChangeStatus с фильтром по модулю результата.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Result::sendEvent` передает заполненный результат в [`Tracking::changeStatus`](../../tracking/change-status.md). Тот отправляет событие `OnMailEventMailChangeStatus`, чтобы модуль обновил статус письма в своих записях.

Сигнатура метода в классе `Bitrix\Main\Mail\Callback\Result`:

```php
public function sendEvent()
```

## Возвращаемое значение

Метод возвращает результат `Tracking::changeStatus`. Тот возвращает `true`, если ни один обработчик не вернул результат с типом ошибки, и `false`, если хотя бы один обработчик вернул ошибку.

## Особенности

`Tracking::changeStatus` строит фильтр события из модуля результата, поэтому событие получают только обработчики этого модуля. Если модуль не задан, фильтр пустой и событие получают обработчики всех модулей.

Обработчики вызываются синхронно, в том же запросе. Модуль, который получил событие, сам решает, что делать с результатом: проверить принадлежность методом [isBelongTo](is-belong-to.md), обновить запись или пропустить результат.

## Примеры

**Пример.** Код заполняет результат для модуля без обработчиков события и проверяет, что отправка не завершилась ошибкой обработчика. Ветка вывода зависит от результата вызова:

```php
<?php
use Bitrix\Main\Mail\Callback\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = (new Result())
    ->setModuleId('demo_module')
    ->setEntityType('demo_letter')
    ->setEntityId('42')
    ->setEmail('demo@example.ru')
    ->setDateSent(1700000000)
    ->setError(false)
    ->setPermanentError(false)
    ->setBlacklistable(false)
    ->setDescription('DELIVERED')
    ->setMessage('Message accepted');

if ($result->sendEvent())
{
    echo 'Событие отправлено, обработчики не вернули ошибку' . PHP_EOL;
}
else
{
    echo 'Обработчик вернул ошибку' . PHP_EOL;
}
```

Вывод зависит от обработчиков события, которые зарегистрированы в установке:

```text
Событие отправлено, обработчики не вернули ошибку
```

## Смотрите также

- [isBelongTo](is-belong-to.md)
- [isError](is-error.md)
