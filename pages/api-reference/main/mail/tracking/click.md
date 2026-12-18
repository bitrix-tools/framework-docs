---
title: Передать событие перехода Tracking::click
description: Метод Tracking::click отправляет модулю событие OnMailEventMailClick с полями перехода. Переход записывается, только если опция track_outgoing_emails_click включена.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Tracking::click` передает модулю данные перехода по ссылке из письма. Модуль записывает переход в своем обработчике события.

Сигнатура метода в классе `Bitrix\Main\Mail\Tracking`:

```php
public static function click(array $data)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| data\* | `array` | Данные перехода с ключами `MODULE_ID` и `FIELDS` |

| Ключ | Тип | Описание |
| --- | --- | --- |
| MODULE_ID | `string` | Идентификатор модуля, который записывает переход. Без ключа событие получают все модули |
| FIELDS\* | `array` | Поля перехода, обычно `URL` с адресом и `IP` с адресом получателя |

## Возвращаемое значение

`true`, если событие отправлено и ни один обработчик не вернул результат с типом `ERROR`. Метод возвращает `false`, если опция `track_outgoing_emails_click` выключена или хотя бы один обработчик вернул результат с типом `ERROR`.

## Особенности

Метод проверяет опцию `main/track_outgoing_emails_click`. По умолчанию опция включена, значение `Y`. Если опция не равна `Y`, метод возвращает `false` и событие не отправляет.

Метод [clickFromRequest](click-from-request.md) добавляет в поля ключи `URL` и `IP` и вызывает `click`.

## Примеры

**Пример.** Код передает модулю `demo` данные перехода:

```php
<?php
use Bitrix\Main\Mail\Tracking;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$data = [
    'MODULE_ID' => 'demo',
    'FIELDS' => [
        'RECIPIENT_ID' => 42,
        'URL' => 'https://example.ru/order/',
        'IP' => '203.0.113.10',
    ],
];

echo Tracking::click($data) ? 'true' : 'false';
```

Код выведет `true`.

## Смотрите также

- [clickFromRequest](click-from-request.md)
- [read](read.md)
