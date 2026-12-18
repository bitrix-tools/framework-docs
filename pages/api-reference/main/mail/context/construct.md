---
title: Создать контекст Context::__construct
description: Конструктор Context::__construct создает контекст отправки письма и заполняет свойства из массива, вызывая для каждого ключа сеттер set<Ключ>.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `Context::__construct` создает контекст отправки письма. Массив параметров необязателен, без него контекст остается с пустыми свойствами.

Сигнатура метода в классе `Bitrix\Main\Mail\Context`:

```php
public function __construct(?array $params = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| params | `array`, `null` | Пары «ключ — значение». Для ключа `Category` вызывается метод `setCategory`, для ключа `Priority` — метод `setPriority` |

## Особенности

Для каждого ключа массива конструктор составляет имя сеттера по шаблону `set<Ключ>` и вызывает его, если такой метод есть у объекта. Неизвестный ключ пропускается без ошибки.

Набор ключей не ограничен свойствами класса. Конструктор вызывает любой подходящий метод вида `set<Ключ>`, который объявлен у объекта.

## Примеры

**Пример.** Код создает контекст из массива с категорией и приоритетом и добавляет неизвестный ключ:

```php
<?php
use Bitrix\Main\Mail\Context;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$context = new Context([
    'Category' => Context::CAT_EXTERNAL,
    'Priority' => Context::PRIORITY_LOW,
    'Unknown' => 'ignored',
]);

echo $context->getCategory() . PHP_EOL;
echo $context->getPriority() . PHP_EOL;
var_dump($context->getKeepAlive());
```

Код выведет:

```text
1
3
NULL
```

## Смотрите также

- [Context::setCategory](set-category.md)
- [Context::setPriority](set-priority.md)
