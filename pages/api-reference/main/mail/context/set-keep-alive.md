---
title: Задать режим постоянного соединения Context::setKeepAlive
description: Метод Context::setKeepAlive записывает режим постоянного SMTP-соединения и не возвращает объект, поэтому в цепочку вызовов не входит.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Context::setKeepAlive` записывает режим постоянного SMTP-соединения. Режим задают константой класса `Smtp\Mailer`, например `KEEP_ALIVE_ALWAYS` для рассылки.

Сигнатура метода в классе `Bitrix\Main\Mail\Context`:

```php
public function setKeepAlive(?string $keepAlive)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| keepAlive | `string`, `null` | Режим соединения. Обычно `KEEP_ALIVE_ALWAYS`, `KEEP_ALIVE_NONE` или `KEEP_ALIVE_OPTIONAL` из класса `Smtp\Mailer` |

## Возвращаемое значение

Метод ничего не возвращает. Поэтому вызов нельзя поставить в цепочку после других сеттеров.

## Особенности

Режим действует на `Smtp\Mailer`, который создается для контекста. `Smtp\Mailer` запоминает отправителя по хешу контекста, поэтому один режим соединения действует на все письма с одинаковыми настройками.

Значения режима разбирает `Smtp\Mailer::getInstance` в операторе `switch`.

| Значение | Что делает `Smtp\Mailer` |
| --- | --- |
| `KEEP_ALIVE_NONE` и любое другое значение, включая `null` | Не держит соединение с SMTP-сервером открытым. Это режим по умолчанию |
| `KEEP_ALIVE_ALWAYS` | Держит соединение открытым, а в конце хита закрывает его фоновой задачей |
| `KEEP_ALIVE_OPTIONAL` | Держит соединение открытым без автоматического закрытия |

## Примеры

**Пример.** Код задает режим соединения отдельным вызовом и выводит сохраненное значение:

```php
<?php
use Bitrix\Main\Mail\Context;
use Bitrix\Main\Mail\Smtp\Mailer;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$context = new Context();
$context->setKeepAlive(Mailer::KEEP_ALIVE_ALWAYS);

echo $context->getKeepAlive() . PHP_EOL;
var_dump($context->setKeepAlive(Mailer::KEEP_ALIVE_NONE));
```

Код выведет:

```text
keep_alive_always
NULL
```

## Смотрите также

- [Context::getKeepAlive](get-keep-alive.md)
- [Context](index.md)
