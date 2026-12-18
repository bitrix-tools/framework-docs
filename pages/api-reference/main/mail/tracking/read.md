---
title: Передать событие прочтения Tracking::read
description: Метод Tracking::read отправляет модулю событие OnMailEventMailRead с полями письма. Прочтение записывается, только если опция track_outgoing_emails_read включена.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Tracking::read` передает модулю данные о прочтении письма. Модуль отмечает прочтение в своем обработчике события.

Сигнатура метода в классе `Bitrix\Main\Mail\Tracking`:

```php
public static function read(array $data)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| data\* | `array` | Данные письма с ключами `MODULE_ID` и `FIELDS` |

| Ключ | Тип | Описание |
| --- | --- | --- |
| MODULE_ID | `string` | Идентификатор модуля, который отмечает прочтение. Без ключа событие получают все модули |
| FIELDS\* | `array` | Поля письма, обычно `IP` с адресом получателя |

## Возвращаемое значение

`true`, если событие отправлено и ни один обработчик не вернул результат с типом `ERROR`. Метод возвращает `false`, если опция `track_outgoing_emails_read` выключена или хотя бы один обработчик вернул результат с типом `ERROR`.

## Особенности

Метод проверяет опцию `main/track_outgoing_emails_read`. По умолчанию опция включена, значение `Y`. Если опция не равна `Y`, метод возвращает `false` и событие не отправляет.

Метод [readFromRequest](read-from-request.md) добавляет в поля ключ `IP` и вызывает `read`.

## Примеры

**Пример.** Код передает модулю `demo` данные прочтения:

```php
<?php
use Bitrix\Main\Mail\Tracking;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$data = [
    'MODULE_ID' => 'demo',
    'FIELDS' => [
        'RECIPIENT_ID' => 42,
        'IP' => '203.0.113.10',
    ],
];

echo Tracking::read($data) ? 'true' : 'false';
```

Код выведет `true`.

## Смотрите также

- [readFromRequest](read-from-request.md)
- [click](click.md)
