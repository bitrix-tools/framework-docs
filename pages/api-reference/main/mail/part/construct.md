---
title: Создать часть письма методом Part::__construct
description: Конструктор Part создает часть письма с пустыми заголовками и телом и берет перевод строки из Mail::getMailEol.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `Part::__construct` создает часть письма и записывает перевод строки, который возвращает `Mail::getMailEol`. Заголовки и тело остаются пустыми, их задают методы [addHeader](add-header.md) и [setBody](set-body.md).

Сигнатура метода в классе `Bitrix\Main\Mail\Part`:

```php
public function __construct()
```

## Возвращаемое значение

Конструктор не возвращает значение. После создания объекта метод [getHeaders](get-headers.md) возвращает пустой массив, а метод [getBody](get-body.md) возвращает пустую строку.

## Особенности

Перевод строки конструктор получает из `Mail::getMailEol`. На PHP 8 и выше метод возвращает `\r\n`. На более старых версиях PHP результат зависит от операционной системы, это `\r\n` в Windows, `\n` в Unix и `\r` в macOS.

Метод `Mail::getMailEol` запоминает значение в статической переменной, поэтому части, созданные за один запуск, получают одно и то же значение. Метод [setEol](set-eol.md) может заменить его у отдельной части.

## Примеры

**Пример.** Код создает часть и проверяет ее начальное состояние:

```php
<?php
use Bitrix\Main\Mail\Part;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$part = new Part();

var_dump($part instanceof Part);
var_dump($part->getHeaders());
var_dump($part->getBody());
```

Код выведет:

```text
bool(true)
array(0) {
}
string(0) ""
```

## Смотрите также

- [getEol](get-eol.md)
- [addHeader](add-header.md)
- [setBody](set-body.md)
- [Mail::getMailEol](../mail/get-mail-eol.md)
