---
title: Создать SMTP-конфигурацию методом Config::__construct
description: Конструктор Config заполняет конфигурацию SMTP-сервера по массиву параметров и вызывает сеттер для каждого ключа, у которого такой сеттер есть.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `Config::__construct` создает конфигурацию SMTP-сервера. Массив параметров необязателен. Без параметров свойства остаются пустыми, а [getIsOauth](get-is-oauth.md) возвращает `false`.

Сигнатура метода в классе `Bitrix\Main\Mail\Smtp\Config`:

```php
public function __construct(?array $params = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| params | `array` | Параметры конфигурации. Ключ совпадает с именем сеттера без приставки `set`, то есть `from`, `host`, `port`, `protocol`, `login`, `password`, `isOauth`. Ключ без сеттера пропускается. По умолчанию — `null` |

## Возвращаемое значение

Конструктор не возвращает значение.

## Особенности

Для каждого ключа массива конструктор собирает имя сеттера `set<Ключ>` и вызывает метод, если он существует. Ключи, для которых сеттера нет, пропускаются без ошибки, значение такого ключа не записывается.

Регистр букв в ключе не важен, потому что имена методов в PHP нечувствительны к регистру. Ключи `from` и `From` вызывают один и тот же [setFrom](set-from.md).

Сеттеры сохраняют значения без проверки. Исключений два: [setPort](set-port.md) приводит значение к `int`, а [setIsOauth](set-is-oauth.md) приводит значение к `bool`.

## Примеры

**Пример.** Код создает конфигурацию из массива и выводит значения, которые записали сеттеры:

```php
<?php
use Bitrix\Main\Mail\Smtp\Config;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$config = new Config([
    'from' => 'demo@example.ru',
    'host' => 'smtp.example.ru',
    'port' => '465',
    'protocol' => 'smtps',
    'login' => 'demo@example.ru',
    'password' => 'demo-password',
    'isOauth' => false,
    // сеттера для ключа timeout в классе нет, ключ пропускается
    'timeout' => 30,
]);

var_dump($config->getFrom());
var_dump($config->getHost());
var_dump($config->getPort());
var_dump($config->getProtocol());
var_dump($config->getLogin());
var_dump($config->getIsOauth());
```

Код выведет:

```text
string(15) "demo@example.ru"
string(15) "smtp.example.ru"
int(465)
string(5) "smtps"
string(15) "demo@example.ru"
bool(false)
```

## Смотрите также

- [setFrom](set-from.md)
- [Context::setSmtp](../../context/set-smtp.md)
