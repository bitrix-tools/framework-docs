---
title: Получить списки подписок Tracking::getSubscriptionList
description: Метод Tracking::getSubscriptionList собирает списки подписок модулей через событие OnMailEventSubscriptionList и возвращает список выбранного модуля.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Tracking::getSubscriptionList` собирает списки подписок, которые возвращают модули. Списки показывает страница отписки, чтобы получатель выбрал, от чего отказаться.

Сигнатура метода в классе `Bitrix\Main\Mail\Tracking`:

```php
public static function getSubscriptionList($data)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| data\* | `array` | Данные подписки |

Массив `data` содержит ключи:

| Ключ | Тип | Описание |
| --- | --- | --- |
| MODULE_ID | `string` | Идентификатор модуля, список которого нужен. Без ключа метод возвращает списки всех модулей |
| FIELDS\* | `array` | Поля подписчика, которые получает обработчик события |

## Возвращаемое значение

Массив списков подписок или `false`, если ключ `FIELDS` не массив либо обработчик вернул результат с типом `ERROR`.

Если в данных есть ключ `MODULE_ID`, метод возвращает список этого модуля. Без ключа метод возвращает массив, где ключ — идентификатор модуля, а значение — список подписок.

## Особенности

Списки метод собирает событием `OnMailEventSubscriptionList`. Параметр события — массив `FIELDS`, фильтр — идентификатор модуля из данных.

Обработчик возвращает список в параметре `LIST`. Метод кладет его под ключом модуля из результата события.

Для модуля `main` метод дополнительно вызывает внутренний обработчик `EventManager::onMailEventSubscriptionList` и добавляет его список к результатам.

Фильтр по модулю пропускает только обработчики, зарегистрированные в базе за этим модулем. Обработчик, добавленный в текущем запросе через `EventManager::addEventHandler`, фильтр не проходит.

## Примеры

**Пример.** Код запрашивает список подписок модуля `main` для адреса получателя и выводит его в JSON:

```php
<?php
use Bitrix\Main\Mail\Tracking;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$list = Tracking::getSubscriptionList([
    'MODULE_ID' => 'main',
    'FIELDS' => ['CODE' => 'demo@example.ru'],
]);

echo json_encode($list, JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES) . PHP_EOL;
```

Например:

```text
[{"ID":"main/mail/event","NAME":"Mail events","DESC":"","SELECTED":true}]
```

## Смотрите также

- [subscribe](subscribe.md)
- [unsubscribe](unsubscribe.md)
