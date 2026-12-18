---
title: Создать объект через фабрику EventMessageCompiler::createInstance
description: Фабричный метод EventMessageCompiler::createInstance создает объект класса и принимает те же параметры, что конструктор. Возвращает экземпляр текущего класса.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Фабричный метод `EventMessageCompiler::createInstance` создает объект класса и принимает те же параметры, что [конструктор](construct.md). Метод вызывается из `Event::handleEvent`, который собирает параметры письма.

Сигнатура метода в классе `Bitrix\Main\Mail\EventMessageCompiler`:

```php
public static function createInstance(array $arMessageParams)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| arMessageParams\* | `array` | Задает поля события, почтовый шаблон, сайт и кодировку письма. Состав ключей описан в [конструкторе](construct.md) |

## Возвращаемое значение

Метод возвращает объект класса, в котором вызван. Класс не объявлен `final`, поэтому наследник получает объект своего класса.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\ArgumentTypeException` | В параметрах нет обязательного ключа `FIELDS`, `MESSAGE`, `SITE` или `CHARSET` |

## Примеры

**Пример.** Код создает объект через фабрику и собирает письмо:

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

$compiler = EventMessageCompiler::createInstance($params);

var_dump($compiler instanceof EventMessageCompiler);

$compiler->compile();

echo $compiler->getMailSubject() . PHP_EOL;
```

Код выведет:

```text
bool(true)
Заказ №42
```

## Смотрите также

- [EventMessageCompiler::__construct](construct.md)
