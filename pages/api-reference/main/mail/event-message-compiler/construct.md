---
title: Создать объект EventMessageCompiler::__construct
description: Конструктор EventMessageCompiler принимает поля события, шаблон письма, сайт и кодировку. Без ключа FIELDS, MESSAGE, SITE или CHARSET метод бросает ArgumentTypeException.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `EventMessageCompiler::__construct` создает объект и подготавливает поля события и сайта для подстановки в шаблон. Кодировку конструктор записывает сразу, остальные поля заполняет метод [compile](compile.md).

Сигнатура метода в классе `Bitrix\Main\Mail\EventMessageCompiler`:

```php
public function __construct(array $arMessageParams)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| arMessageParams\* | `array` | Задает поля события, почтовый шаблон, сайт и кодировку письма |

Ключи массива `arMessageParams`:

| Ключ | Описание |
| --- | --- |
| FIELDS<br>`array` | Поля события, которые подставляются в шаблон письма |
| MESSAGE<br>`array` | Почтовый шаблон, его ключи описаны ниже |
| SITE<br>`string`, `array` | Код сайта или массив кодов. По первому коду находятся поля сайта |
| CHARSET<br>`string` | Кодировка письма |
| EVENT<br>`array` | Данные события. Ключи описаны ниже |

Ключи массива `MESSAGE`:

| Ключ | Описание |
| --- | --- |
| ID<br>`int` | Идентификатор шаблона. Входит в идентификатор письма, а при значении больше нуля разрешает запись `MESSAGE_PHP` в шаблон |
| BODY_TYPE<br>`string` | Тип содержимого письма, `html` или `text` |
| SUBJECT<br>`string` | Тема письма с полями события |
| EMAIL_TO<br>`string` | Получатели письма с полями события |
| EMAIL_FROM<br>`string` | Отправитель письма с полями события |
| MESSAGE<br>`string` | Тело письма с полями события |
| MESSAGE_PHP<br>`string` | Тело письма, переведенное в PHP. Если значение пустое, тело строится из `MESSAGE` |
| SITE_TEMPLATE_ID<br>`string` | Идентификатор шаблона сайта для оформления письма |
| BCC<br>`string` | Скрытая копия |
| CC<br>`string` | Копия |
| REPLY_TO<br>`string` | Адрес для ответа |
| IN_REPLY_TO<br>`string` | Идентификатор письма, на которое отвечает это письмо |
| PRIORITY<br>`string` | Приоритет письма |
| ADDITIONAL_FIELD<br>`array` | Дополнительные заголовки. Каждый элемент содержит ключи `NAME` и `VALUE` |
| FILE<br>`array` | Идентификаторы файлов вложений из базы данных |
| DATE_INSERT<br>`string` | Дата шаблона |

Ключи массива `EVENT`:

| Ключ | Описание |
| --- | --- |
| LANGUAGE_ID<br>`string` | Язык события. Если ключ задан, язык сайта его не заменяет |
| ID<br>`int` | Идентификатор события. Входит в идентификатор письма |
| DATE_INSERT<br>`string` | Дата события. Добавляется к идентификатору письма |
| DUPLICATE<br>`string` | Значение `Y` добавляет в скрытую копию адрес из опции `all_bcc` |
| EVENT_NAME<br>`string` | Имя события. Становится заголовком `X-EVENT_NAME` |
| FILE<br>`array` | Идентификаторы файлов события из базы данных |
| FILES_CONTENT<br>`array` | Вложения, переданные содержимым, без файлов в базе данных |

Поля сайта добавляются к полям события. Одноименное поле из `FIELDS` сохраняет значение события. Для найденного сайта это `SITE_NAME`, `SERVER_NAME`, `DEFAULT_EMAIL_FROM`, `LANGUAGE_ID`, `SITE_ID` и `SITE_DIR`. Для ненайденного сайта остаются только `SITE_NAME`, `SERVER_NAME` и `DEFAULT_EMAIL_FROM` из опций `site_name`, `server_name` и `email_from`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\ArgumentTypeException` | Не передан обязательный ключ `FIELDS`, `MESSAGE`, `SITE` или `CHARSET`. Сообщение содержит имя ключа |

## Особенности

Значения полей события и сайта конструктор приводит к строке. Массив склеивается в строку через запятую с пробелом, поэтому вложенный массив в шаблоне подставляется перечислением значений.

Кодировку конструктор записывает до сборки письма, поэтому [getMailCharset](get-mail-charset.md) возвращает значение сразу после создания объекта.

## Примеры

**Пример.** Код создает объект и читает кодировку, затем передает параметры без кодировки:

```php
<?php
use Bitrix\Main\Mail\EventMessageCompiler;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$params = [
    'FIELDS' => [
        'ORDER_ID' => '42',
    ],
    'MESSAGE' => [
        'ID' => 0,
        'BODY_TYPE' => 'text',
        'SUBJECT' => 'Заказ №#ORDER_ID#',
        'EMAIL_TO' => 'demo@example.ru',
        'EMAIL_FROM' => 'shop@example.ru',
        'MESSAGE' => 'Заказ №#ORDER_ID# готов',
        'MESSAGE_PHP' => '',
    ],
    'SITE' => 's1',
    'CHARSET' => 'UTF-8',
];

$compiler = new EventMessageCompiler($params);

echo $compiler->getMailCharset() . PHP_EOL;
var_dump($compiler->getMailTo());

unset($params['CHARSET']);

try
{
    new EventMessageCompiler($params);
}
catch (\Bitrix\Main\ArgumentTypeException $e)
{
    echo $e->getMessage() . PHP_EOL;
}
```

Код выведет:

```text
UTF-8
NULL
The value of an argument 'CHARSET' has an invalid type
```

До сборки письма получатель не заполнен, поэтому [getMailTo](get-mail-to.md) возвращает `NULL`.

## Смотрите также

- [EventMessageCompiler::compile](compile.md)
- [EventMessageCompiler::getMailCharset](get-mail-charset.md)
