---
title: Включить подписку Tracking::subscribe
description: Метод Tracking::subscribe отправляет модулю событие OnMailEventSubscriptionEnable. Обработчик модуля включает подписку получателя.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Tracking::subscribe` сообщает модулю, что получатель хочет получать рассылки. Модуль включает подписку в своем обработчике события.

Сигнатура метода в классе `Bitrix\Main\Mail\Tracking`:

```php
public static function subscribe($data)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| data\* | `array` | Данные подписки с ключами `MODULE_ID` и `FIELDS` |

| Ключ | Тип | Описание |
| --- | --- | --- |
| MODULE_ID\* | `string` | Идентификатор модуля, который включает подписку |
| FIELDS\* | `array` | Поля подписчика для обработчика события |

## Возвращаемое значение

`true`, если событие отправлено и ни один обработчик не вернул результат с типом `ERROR`. Метод возвращает `false`, если ключ `FIELDS` не массив или хотя бы один обработчик вернул результат с типом `ERROR`.

## Особенности

Метод отправляет событие `OnMailEventSubscriptionEnable` с фильтром по модулю из ключа `MODULE_ID`.

Фильтр пропускает только обработчики, зарегистрированные в базе за этим модулем. Обработчик, добавленный в текущем запросе через `EventManager::addEventHandler`, фильтр не проходит.

## Примеры

**Пример.** Код отправляет модулю `demo` событие включения подписки:

```php
<?php
use Bitrix\Main\Mail\Tracking;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$data = [
    'MODULE_ID' => 'demo',
    'FIELDS' => ['CODE' => 'demo@example.ru'],
];

echo Tracking::subscribe($data) ? 'true' : 'false';
```

Код выведет `true`.

## Смотрите также

- [unsubscribe](unsubscribe.md)
- [getSubscriptionList](get-subscription-list.md)
