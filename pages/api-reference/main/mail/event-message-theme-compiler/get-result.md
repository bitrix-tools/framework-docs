---
title: Получить готовое тело письма EventMessageThemeCompiler::getResult
description: Метод EventMessageThemeCompiler::getResult возвращает тело письма, собранное методом execute. До выполнения метода значение пустое.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EventMessageThemeCompiler::getResult` возвращает строку, которую собрал [execute](execute.md). В строку входят пролог темы, тело письма и эпилог темы.

Сигнатура метода в классе `Bitrix\Main\Mail\EventMessageThemeCompiler`:

```php
public function getResult()
```

## Возвращаемое значение

Метод возвращает строку с результатом выполнения темы и тела письма. До вызова [execute](execute.md) значение — пустая строка.

## Особенности

Метод возвращает уже готовую строку. Метки стилей в ней заменены содержимым файлов стилей, это делает `execute` после выполнения тела.

`EventMessageCompiler::setMailBody` забирает результат этим методом и записывает его в тело письма.

## Примеры

**Пример.** Код читает результат до выполнения и после него:

```php
<?php
use Bitrix\Main\Mail\EventMessageThemeCompiler;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$compiler = new EventMessageThemeCompiler(null, 'Заказ №<?=$arParams["ORDER_ID"]?> принят', false);
$compiler->setParams(['ORDER_ID' => '42']);

var_dump($compiler->getResult());

$compiler->execute();

echo $compiler->getResult() . PHP_EOL;
```

Код выведет:

```text
string(0) ""
Заказ №42 принят
```

## Смотрите также

- [EventMessageThemeCompiler::execute](execute.md)
- [EventMessageCompiler::getMailBody](../event-message-compiler/get-mail-body.md)
