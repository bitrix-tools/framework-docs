---
title: Создать письмо методом Mail::createInstance
description: Метод Mail::createInstance создает объект письма через фабричный метод. Он возвращает новый объект того класса, у которого вызван.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Mail::createInstance` создает объект письма через фабричный метод. Он вызывает конструктор с теми же параметрами, что получил сам. Метод нужен в коде, который работает с наследником класса и не должен зависеть от его имени.

Сигнатура метода в классе `Bitrix\Main\Mail\Mail`:

```php
public static function createInstance(array $mailParams)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| mailParams\* | `array` | Параметры письма. Набор ключей совпадает с параметрами [конструктора](construct.md) |

## Возвращаемое значение

Метод возвращает объект письма. Класс объекта определяет позднее статическое связывание, поэтому наследник получает свой объект, а не объект `Mail`.

## Примеры

**Пример.** Код создает письмо фабричным методом и выводит получателя и признак сборки тела:

```php
<?php
use Bitrix\Main\Mail\Mail;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$mail = Mail::createInstance([
    'TO' => 'demo@example.ru',
    'SUBJECT' => 'Заказ №42 принят',
    'BODY' => 'Ваш заказ №42 принят',
    'HEADER' => ['From' => 'shop@example.ru'],
    'CHARSET' => 'UTF-8',
    'CONTENT_TYPE' => 'text',
]);

var_dump($mail instanceof Mail);
echo $mail->getTo() . PHP_EOL;
var_dump(str_contains($mail->getBody(), 'Ваш заказ №42 принят'));
```

Код выведет:

```text
bool(true)
demo@example.ru
bool(true)
```

## Смотрите также

- [__construct](construct.md)
- [send](send.md)
- [Mail](index.md)
