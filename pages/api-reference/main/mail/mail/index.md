---
title: Mail
description: Класс Bitrix\Main\Mail\Mail собирает письмо из массива параметров и отправляет его функцией bxmail. Методы класса задают получателя, тему, заголовки, тело и вложения и возвращают готовые части письма.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Mail`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Mail` собирает письмо из массива параметров и отправляет его. Массив задает получателя, тему, заголовки, тело и вложения, а класс дописывает служебные заголовки, кодирует текст и собирает MIME-структуру.

К классу приходят, когда нужно отправить готовое письмо или собрать его части без отправки. Методы [setTo](set-to.md), [setSubject](set-subject.md), [setHeaders](set-headers.md) и [setBody](set-body.md) меняют части письма, методы [getTo](get-to.md), [getSubject](get-subject.md), [getHeaders](get-headers.md) и [getBody](get-body.md) возвращают их в готовом для отправки виде.

В ядре класс вызывается из [`Event::handleEvent`](../event/handle-event.md), когда отправляет письмо по почтовому шаблону. Шаблон собирает [EventMessageCompiler](../event-message-compiler/index.md), а `Mail` отправляет уже готовые поля письма.

Общая статья о почте и настройке отправки — [Почта](../../../../cms-basics/mail.md).

## Параметры конструктора

Массив параметров конструктора задает письмо. Часть ключей читается без проверки наличия, поэтому передавайте их всегда.

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| TO\* | `string` | Получатель. Значение обрезается от пробелов по краям через [setTo](set-to.md) |
| SUBJECT\* | `string` | Тема письма |
| BODY\* | `string` | Тело письма. Значение обрабатывает [setBody](set-body.md) |
| HEADER\* | `array` | Заголовки письма, ключ массива — имя заголовка. Должен быть массивом, иначе конструктор завершится ошибкой типа |
| CHARSET\* | `string` | Кодировка письма, например `UTF-8`. Без ключа конструктор выдаст предупреждение PHP, а кодировка останется пустой |
| CONTENT_TYPE\* | `string` | Тип содержимого. Значение `html` собирает HTML-письмо, любое другое значение — текстовое. Без ключа конструктор выдаст предупреждение PHP |
| MESSAGE_ID | `string` | Идентификатор письма. По умолчанию — `null`. При включенной опции `send_mid` попадает в заголовок `X-MID` и в тело |
| ATTACHMENT | `array` | Вложения письма. По умолчанию — пустой массив |
| TRACK_READ | `array` | Данные для отслеживания прочтения с ключами `MODULE_ID`, `FIELDS` и `URL_PAGE` |
| TRACK_CLICK | `array` | Данные для отслеживания переходов с ключами `MODULE_ID`, `FIELDS`, `URL_PAGE` и `URL_PARAMS` |
| LINK_PROTOCOL | `string` | Протокол для ссылок в письме. Заменяет опцию `mail_link_protocol` |
| LINK_DOMAIN | `string` | Домен для ссылок и картинок в письме. Заменяет опцию `server_name` |
| USE_BLACKLIST | `bool` | Проверять получателей по черному списку. По умолчанию — `true` |
| GENERATE_TEXT_VERSION | `bool` | Собирать текстовую версию письма. Значение по умолчанию берется из опции `mail_gen_text_version` |
| CONTEXT | `Context` | Контекст отправки. Объект [Context](../context/index.md) |

## Опции модуля {#opcii-modulya}

Метод [initSettings](init-settings.md) читает опции модуля `main` и константу `BX_MS_SMTP`, конструктор вызывает метод при создании объекта. Значения по умолчанию перечислены так, как они заданы в вызове `Config\Option::get`.

| Опция | Значение по умолчанию | На что влияет |
| --- | --- | --- |
| `fill_to_mail` | `N` | Подставляет получателя в заголовок `To` при сборке заголовков |
| `convert_mail_header` | `Y` | Кодирует заголовки, тему и получателя в MIME-формате |
| `send_mid` | `N` | Добавляет заголовок `X-MID` и строку `MID #…` в тело письма |
| `CONVERT_UNIX_NEWLINE_2_WINDOWS` | `N` | Заменяет переводы строк `\n` на `\r\n` в собранном теле |
| `attach_images` | `N` | Встраивает картинки из тела письма как связанные части |
| `mail_encode_base64` | `N` | Кодирует части письма в base64 |
| `mail_encode_quoted_printable` | `N` | Кодирует части письма в quoted-printable, если base64 выключен |
| `server_name` | пустая строка | Домен для ссылок и картинок, если ключ `LINK_DOMAIN` не задан |
| `mail_link_protocol` | `http` | Протокол для ссылок, если ключ `LINK_PROTOCOL` не задан |
| `mail_gen_text_version` | `Y` | Собирает текстовую версию письма в часть `multipart/alternative` |
| `max_file_size` | `0` | Предельный размер вложений в байтах. Значение `0` снимает ограничение |
| `mail_additional_parameters` | пустая строка | Дополнительные параметры для функции отправки, если они не переданы в [setAdditionalParameters](set-additional-parameters.md) |
| `track_outgoing_emails_read` | `Y` | Разрешает отслеживание прочтения |
| `track_outgoing_emails_click` | `Y` | Разрешает отслеживание переходов |

Константа `BX_MS_SMTP` со значением `true` включает режим MS SMTP. В этом режиме из заголовков `From`, `To`, `Reply-To` и из получателя убирается имя и остается адрес.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает объект письма из массива параметров | |
| [createInstance](create-instance.md) | Создает объект письма через фабричный метод | |
| [send](send.md) | Отправляет письмо и возвращает признак успеха | |
| [sendResult](send-result.md) | Отправляет письмо и возвращает результат с кодами ошибок | |
| [canSend](can-send.md) | Проверяет, можно ли отправить письмо получателю | |
| [initSettings](init-settings.md) | Читает опции модуля и заполняет настройки письма | |
| [setAdditionalParameters](set-additional-parameters.md) | Задает дополнительные параметры отправки | |
| [setBody](set-body.md) | Собирает тело письма и его MIME-части | |
| [hasAttachment](has-attachment.md) | Проверяет, есть ли у письма вложения | |
| [hasImageAttachment](has-image-attachment.md) | Проверяет, есть ли среди вложений картинки | |
| [setAttachment](set-attachment.md) | Добавляет вложения в MIME-структуру письма | |
| [setHeaders](set-headers.md) | Задает заголовки письма | |
| [setSubject](set-subject.md) | Задает тему письма | |
| [setTo](set-to.md) | Задает получателя письма | |
| [getBody](get-body.md) | Возвращает тело письма с MIME-разделителями | |
| [getHeaders](get-headers.md) | Возвращает заголовки письма строкой | |
| [getMessageId](get-message-id.md) | Возвращает идентификатор письма | |
| [getSubject](get-subject.md) | Возвращает тему письма | |
| [getTo](get-to.md) | Возвращает получателя в виде для отправки | |
| [getAdditionalParameters](get-additional-parameters.md) | Возвращает дополнительные параметры отправки | |
| [getContext](get-context.md) | Возвращает контекст отправки | |
| [dump](dump.md) | Возвращает все части письма одной строкой | |
| [is8Bit](is-8-bit.md) | Проверяет, есть ли в строке байты вне ASCII | |
| [encodeMimeString](encode-mime-string.md) | Кодирует строку заголовка в MIME-формат | |
| [encodeSubject](encode-subject.md) | Кодирует тему письма в MIME-формат | |
| [encodeHeaderFrom](encode-header-from.md) | Кодирует заголовок с адресом в MIME-формат | |
| [getMailEol](get-mail-eol.md) | Возвращает символ перевода строки для письма | |
| [replaceImages](replace-images.md) | Дополняет адреса картинок протоколом и доменом | |
| [replaceHrefs](replace-hrefs.md) | Дополняет адреса ссылок протоколом и доменом | |
| [trackClick](track-click.md) | Оборачивает ссылку адресом отслеживания перехода | |
| [toPunycode](to-punycode.md) | Переводит домен в адресе в Punycode | |

## Особенности

Конструктор читает ключи `CHARSET` и `CONTENT_TYPE` без проверки наличия. Без них PHP выдаст предупреждение о неопределенном ключе, а письмо соберется с пустой кодировкой. Ключ `HEADER` передается в [setHeaders](set-headers.md) с типом `array`, поэтому без него конструктор завершится ошибкой типа.

Отправку можно отменить обработчиком события `OnBeforeMailSend`. Обработчик получает массив параметров письма и возвращает [EventResult](../../event-result/index.md) с типом ошибки. Тогда письмо не уходит, а [sendResult](send-result.md) возвращает ошибку с кодом `MAIL_SEND_CANCELED`. Обработчик с типом успеха может дописать параметры письма, их класс сливает с исходными через `array_merge`.

Константа `ONLY_EMAIL` ограничивает отправку одним адресом. Если константа задана и значение `TO` с ней не совпадает, письмо не отправляется, а результат отправки остается успешным.

## Смотрите также

- [EventMessageCompiler](../event-message-compiler/index.md)
- [Context](../context/index.md)
- [Converter](../converter/index.md)
- [Result](../../result/index.md)
- [Почта](../../../../cms-basics/mail.md)
