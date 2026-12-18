---
title: Задать адрес отправителя Config::setFrom
description: Метод Config::setFrom записывает адрес отправителя и возвращает объект для цепочки вызовов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Config::setFrom` записывает адрес отправителя. При отправке письма значение читает класс `Bitrix\Main\Mail\Smtp\Mailer` и передает его в PHPMailer.

Сигнатура метода в классе `Bitrix\Main\Mail\Smtp\Config`:

```php
public function setFrom($from)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| from\* | `string` | Адрес отправителя. Метод сохраняет значение как передали |

## Возвращаемое значение

Метод возвращает этот же объект, поэтому вызов можно ставить в цепочку.

## Особенности

Метод не проверяет формат адреса. [getFrom](get-from.md) возвращает ровно то значение, которое записал метод.

Конструктор принимает тот же адрес ключом `from`, поэтому объект можно заполнить массивом.

## Примеры

**Пример.** Код записывает адрес и проверяет, что метод вернул тот же объект:

```php
<?php
use Bitrix\Main\Mail\Smtp\Config;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$config = new Config();
$result = $config->setFrom('demo@example.ru');

var_dump($result === $config);
echo $config->getFrom(), PHP_EOL;
```

Код выведет:

```text
bool(true)
demo@example.ru
```

## Смотрите также

- [getFrom](get-from.md)
- [__construct](construct.md)
