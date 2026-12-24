---
title: Event — отправка почтовых событий
description: Класс Bitrix\Main\Mail\Event записывает почтовое событие в очередь или отправляет письма сразу. Метод handleEvent подбирает почтовые шаблоны события, собирает письмо и отправляет его через Mail::send.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Mail`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Event` отправляет письма по почтовым событиям. Метод [send](send.md) записывает событие в очередь, [sendImmediate](send-immediate.md) формирует и отправляет письма в текущем запросе. Метод [handleEvent](handle-event.md) подбирает активные шаблоны события, собирает письмо через [EventMessageCompiler](../event-message-compiler/index.md) и отправляет его через [Mail::send](../mail/send.md).

К классу приходят, когда модуль или компонент отправляет письмо по типу события, а не готовым текстом. Тип события, сайт и поля подстановки задаются массивом параметров, а текст письма хранится в почтовом шаблоне.

В классическом API те же действия выполняют методы `Send` и `SendImmediate` класса `CEvent`. Оба метода собирают массив параметров и вызывают методы `Event`.

Порядок настройки почты и обработки очереди — в статье [Почта](../../../../cms-basics/mail.md).

## Константы {#konstanty}

| Константа | Значение | Описание |
| --- | --- | --- |
| `SEND_RESULT_NONE` | `N` | Ни одно письмо не дошло до отправки, и обработчик `OnBeforeEventSend` записал в массив результата `Skip = true`. У [sendImmediate](send-immediate.md) есть и второй случай — отмена через `OnBeforeEventAdd` |
| `SEND_RESULT_SUCCESS` | `Y` | Все письма отправлены. Код возвращают [sendImmediate](send-immediate.md) и [handleEvent](handle-event.md) |
| `SEND_RESULT_PARTLY` | `P` | Отправлена часть писем. Код возвращают [sendImmediate](send-immediate.md) и [handleEvent](handle-event.md) |
| `SEND_RESULT_ERROR` | `F` | Ни одно письмо не отправлено. Код возвращают [sendImmediate](send-immediate.md) и [handleEvent](handle-event.md) |
| `SEND_RESULT_TEMPLATE_NOT_FOUND` | `0` | Активных шаблонов нет, сайт из `LID` не найден или обработчики `OnBeforeEventSend` пропустили все шаблоны, не записав `Skip`. Код возвращают [sendImmediate](send-immediate.md) и [handleEvent](handle-event.md) |

Метод [send](send.md) эти коды не возвращает. Он отдает результат записи события в очередь, а код отправки попадает в поле `SUCCESS_EXEC` записи при обработке очереди.

## Параметры события {#parametry-sobytiya}

Массив параметров события читают все три метода. В [handleEvent](handle-event.md) поля подстановки можно передать ключом `FIELDS` или `C_FIELDS`.

| Ключ | Тип | Назначение | Методы |
| --- | --- | --- | --- |
| `EVENT_NAME` | `string` | Код типа почтового события. Метод `send` записывает его в очередь, `handleEvent` ищет по нему шаблоны | `send`, `sendImmediate`, `handleEvent` |
| `LID` | `string`, `array` | Идентификатор сайта или список сайтов. Массив методы `send` и `sendImmediate` склеивают в строку через запятую, `handleEvent` разбирает строку на сайты | `send`, `sendImmediate`, `handleEvent` |
| `C_FIELDS` | `array` | Поля для макросов `#ИМЯ#`. Ключ массива — имя макроса без символов `#` | `send`, `sendImmediate`, `handleEvent` |
| `FIELDS` | `array` | Поля для макросов в `handleEvent`. Если ключа нет, метод берет `C_FIELDS` | `handleEvent` |
| `MESSAGE_ID` | `integer` | Идентификатор почтового шаблона. Если шаблон существует и активен, `handleEvent` отправляет письмо только по нему | `send`, `sendImmediate`, `handleEvent` |
| `FILE` | `array` | Вложения. Принимает идентификаторы файлов и пути к файлам. Метод `send` сохраняет файл из пути и привязывает копию к записи очереди, в сборку письма попадают только числовые идентификаторы | `send`, `sendImmediate`, `handleEvent` |
| `LANGUAGE_ID` | `string` | Код языка шаблонов. Метод `handleEvent` добавляет к выборке шаблоны с этим языком и шаблоны без языка | `send`, `sendImmediate`, `handleEvent` |
| `DUPLICATE` | `string` | Значение `Y` добавляет в скрытую копию адрес из опции `all_bcc`. Значение уходит в сборку заголовков письма | `send`, `sendImmediate`, `handleEvent` |
| `TRACK_READ` | `array` | Данные отслеживания прочтения письма | `handleEvent` |
| `TRACK_CLICK` | `array` | Данные отслеживания переходов по ссылкам письма | `handleEvent` |

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [send](send.md) | Записывает событие в очередь | |
| [sendImmediate](send-immediate.md) | Формирует и отправляет письма сразу | |
| [handleEvent](handle-event.md) | Подбирает шаблоны события и отправляет письма | |

## Смотрите также

- [EventMessageCompiler](../event-message-compiler/index.md)
- [Mail](../mail/index.md)
- [Context](../context/index.md)
- [Почта](../../../../cms-basics/mail.md)
