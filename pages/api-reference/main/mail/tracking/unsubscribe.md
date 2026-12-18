---
title: Выключить подписку Tracking::unsubscribe
description: Метод Tracking::unsubscribe отправляет модулю событие OnMailEventSubscriptionDisable. Для модуля main метод дополнительно записывает адрес в черный список.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Tracking::unsubscribe` сообщает модулю, что получатель отказывается от рассылок. Модуль выключает подписку в своем обработчике события.

Сигнатура метода в классе `Bitrix\Main\Mail\Tracking`:

```php
public static function unsubscribe($data)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| data\* | `array` | Данные подписки с ключами `MODULE_ID` и `FIELDS` |

| Ключ | Тип | Описание |
| --- | --- | --- |
| MODULE_ID\* | `string` | Идентификатор модуля, который выключает подписку |
| FIELDS\* | `array` | Поля подписчика для обработчика события |

## Возвращаемое значение

`true`, если событие отправлено и ни один обработчик не вернул результат с типом `ERROR`. Метод возвращает `false`, если ключ `FIELDS` не массив или хотя бы один обработчик вернул результат с типом `ERROR`.

Для модуля `main` метод возвращает результат внутреннего обработчика `EventManager::onMailEventSubscriptionDisable`.

## Особенности

Метод отправляет событие `OnMailEventSubscriptionDisable` с фильтром по модулю из ключа `MODULE_ID`.

Внутренний обработчик модуля `main` проверяет адрес в ключе `FIELDS['CODE']` и записывает его в черный список. Поэтому отписка от писем `main` меняет данные установки.

## Примеры

**Пример.** Код отправляет модулю `demo` событие отписки:

```php
<?php
use Bitrix\Main\Mail\Tracking;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$data = [
    'MODULE_ID' => 'demo',
    'FIELDS' => ['CODE' => 'demo@example.ru'],
];

echo Tracking::unsubscribe($data) ? 'true' : 'false';
```

Код выведет `true`.

## Смотрите также

- [subscribe](subscribe.md)
- [getLinkUnsub](get-link-unsub.md)
- [getSubscriptionList](get-subscription-list.md)
