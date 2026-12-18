---
title: Создать письмо Mail::__construct
description: Конструктор Mail::__construct собирает письмо из массива параметров. Он задает получателя, тему, тело, заголовки и вложения и сразу готовит MIME-структуру письма.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор собирает письмо из массива параметров и сразу готовит его MIME-структуру. Массив задает получателя, тему, тело, заголовки, вложения и способы отслеживания. Значения по умолчанию для части ключей конструктор берет из опций модуля через [initSettings](init-settings.md).

Сигнатура метода в классе `Bitrix\Main\Mail\Mail`:

```php
public function __construct(array $mailParams)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| mailParams\* | `array` | Параметры письма. Ключи массива перечислены ниже |

Ключи массива `mailParams`.

| Ключ | Тип | Описание |
| --- | --- | --- |
| TO\* | `string` | Получатель. Конструктор передает значение в [setTo](set-to.md), метод обрезает пробелы по краям |
| SUBJECT\* | `string` | Тема письма |
| BODY\* | `string` | Тело письма. Конструктор передает значение в [setBody](set-body.md) |
| HEADER\* | `array` | Заголовки письма. Конструктор передает значение в [setHeaders](set-headers.md), поэтому ключ должен быть массивом |
| CHARSET\* | `string` | Кодировка письма. Конструктор читает ключ без проверки наличия |
| CONTENT_TYPE\* | `string` | Тип содержимого. Значение `html` собирает HTML-письмо с текстовой версией, другое значение — текстовое письмо |
| MESSAGE_ID | `string` | Идентификатор письма. По умолчанию — `null` |
| ATTACHMENT | `array` | Вложения письма. По умолчанию — пустой массив |
| TRACK_READ | `array` | Данные отслеживания прочтения с ключами `MODULE_ID`, `FIELDS` и `URL_PAGE` |
| TRACK_CLICK | `array` | Данные отслеживания переходов с ключами `MODULE_ID`, `FIELDS`, `URL_PAGE` и `URL_PARAMS` |
| LINK_PROTOCOL | `string` | Протокол для ссылок в письме. Пустое значение заменяется опцией `mail_link_protocol` |
| LINK_DOMAIN | `string` | Домен для ссылок и картинок. Пустое значение заменяется опцией `server_name` |
| USE_BLACKLIST | `bool` | Проверять получателей по черному списку. По умолчанию — `true` |
| GENERATE_TEXT_VERSION | `bool` | Собирать текстовую версию письма. По умолчанию берется значение опции `mail_gen_text_version` |
| CONTEXT | `Context` | Контекст отправки. Объект [Context](../context/index.md) |

## Возвращаемое значение

Конструктор ничего не возвращает.

## Особенности

Конструктор вызывает защищенные и публичные методы в фиксированном порядке. Сначала читаются опции модуля через [initSettings](init-settings.md), затем задаются получатель, тема, тело, заголовки и дополнительные параметры отправки. Тело собирается до того, как конструктор сохраняет заголовки, поэтому заголовки из `HEADER` на сборку тела не влияют.

Ключи `CHARSET` и `CONTENT_TYPE` читаются без проверки наличия. Без них PHP выдаст предупреждение о неопределенном ключе, а письмо соберется с пустой кодировкой. Ключ `HEADER` обязателен, потому что [setHeaders](set-headers.md) принимает только массив.

Ссылки отслеживания прочтения и переходов конструктор обнуляет, если опции `track_outgoing_emails_read` или `track_outgoing_emails_click` выключены. Ключ `CONTEXT` принимается, только если передан объект.

Ключ `USE_BLACKLIST` приводится к логическому типу, а ключ `GENERATE_TEXT_VERSION` заменяет значение, которое конструктор прочитал из опции.

## Примеры

**Пример.** Код собирает письмо с вложением и выводит получателя, идентификатор и наличие вложений:

```php
<?php
use Bitrix\Main\Mail\Mail;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$mail = new Mail([
    'TO' => 'demo@example.ru',
    'SUBJECT' => 'Заказ №42 принят',
    'BODY' => 'Ваш заказ №42 принят',
    'HEADER' => ['From' => 'Магазин <shop@example.ru>'],
    'CHARSET' => 'UTF-8',
    'CONTENT_TYPE' => 'text',
    'MESSAGE_ID' => 'demo-message-42',
    'ATTACHMENT' => [
        [
            'NAME' => 'order.txt',
            'CONTENT' => 'Состав заказа',
            'CONTENT_TYPE' => 'text/plain',
            'ID' => 'demo-order',
        ],
    ],
]);

echo $mail->getTo() . PHP_EOL;
echo $mail->getMessageId() . PHP_EOL;
var_dump($mail->hasAttachment());
```

Код выведет:

```text
demo@example.ru
demo-message-42
bool(true)
```

## Смотрите также

- [createInstance](create-instance.md)
- [initSettings](init-settings.md)
- [setBody](set-body.md)
- [Mail](index.md)
