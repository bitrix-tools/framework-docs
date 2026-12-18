---
title: Задать параметры отправки Mail::setAdditionalParameters
description: Метод Mail::setAdditionalParameters задает дополнительные параметры, которые получает функция отправки письма. Пустое значение метод заменяет опцией mail_additional_parameters.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Mail::setAdditionalParameters` задает дополнительные параметры отправки. Их получает функция `bxmail` пятым аргументом. Конструктор вызывает метод без аргументов, поэтому по умолчанию значение берется из опции.

Сигнатура метода в классе `Bitrix\Main\Mail\Mail`:

```php
public function setAdditionalParameters($additionalParameters = '')
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| additionalParameters | `string` | Параметры отправки, например `-f shop@example.ru`. По умолчанию — `""` |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Пустое значение метод заменяет значением опции `mail_additional_parameters`. Поэтому вызвать метод без аргументов достаточно, чтобы вернуть настройку установки.

Сохраненное значение возвращает [getAdditionalParameters](get-additional-parameters.md).

## Примеры

**Пример.** Код выводит параметры до и после вызова метода:

```php
<?php
use Bitrix\Main\Mail\Mail;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$mail = new Mail([
    'TO' => 'demo@example.ru',
    'SUBJECT' => 'Заказ №42 принят',
    'BODY' => 'Ваш заказ №42 принят',
    'HEADER' => ['From' => 'shop@example.ru'],
    'CHARSET' => 'UTF-8',
    'CONTENT_TYPE' => 'text',
]);

echo 'до вызова: ', var_export($mail->getAdditionalParameters(), true), PHP_EOL;

$mail->setAdditionalParameters('-f demo@example.ru');

echo 'после вызова: ', $mail->getAdditionalParameters(), PHP_EOL;
```

Код выведет:

```text
до вызова: ''
после вызова: -f demo@example.ru
```

## Смотрите также

- [getAdditionalParameters](get-additional-parameters.md)
- [initSettings](init-settings.md)
- [send](send.md)
