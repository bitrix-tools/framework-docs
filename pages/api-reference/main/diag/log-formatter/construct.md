---
title: Создать форматтер LogFormatter::__construct
description: Конструктор LogFormatter создает форматтер сообщений логгера и задает, выводить ли значения аргументов в стеке вызовов и до какой длины сокращать строки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `LogFormatter::__construct` создает форматтер и задает, как выводить аргументы функций в стеке вызовов из метки `{trace}`. На остальные метки аргументы конструктора не влияют.

Сигнатура метода в классе `Bitrix\Main\Diag\LogFormatter`:

```php
public function __construct($showArguments = false, $argMaxChars = 30)
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| showArguments | `bool` | Включает вывод значений аргументов. По умолчанию — `false`, и форматтер выводит только тип аргумента |
| argMaxChars | `int` | Задает длину, больше которой форматтер сокращает строковый аргумент. По умолчанию — `30` |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Особенности

При `showArguments` = `false` форматтер выводит вместо аргумента результат функции `gettype`, например `string`, `integer` или `array`.

При `showArguments` = `true` форматтер выводит аргумент так:

| Аргумент | Вывод |
| --- | --- |
| `true`, `false`, `null`, число | `true`, `false`, `null`, число |
| Строка не длиннее `argMaxChars` | Строка в двойных кавычках |
| Строка длиннее `argMaxChars` | Первые и последние `argMaxChars / 2` символов через `...` в кавычках и длина в скобках, например `"yyyyy...yyyyy" (20)` |
| Строка с именем функции или статического метода | `fs:` и имя функции |
| Строка с именем уже загруженного класса или интерфейса. Форматтер не вызывает автозагрузку | `c:` или `i:` и имя |
| Массив-функция, например `[$object, 'method']` | `fa:` и имя в виде `Класс::метод` |
| Другой массив | `array(N)`, где `N` — число элементов |
| Объект | Имя класса в квадратных скобках |
| Ресурс | `r:` и тип ресурса |

Форматтер заменяет перевод строки внутри аргумента символами `\n`.

Передавайте в `argMaxChars` четное число. Для нечетного числа PHP 8.1 и выше выдает предупреждение `Deprecated: Implicit conversion from float … to int loses precision`, потому что половина длины получается дробной.

Если логгер `main.Default` не настроен в `.settings.php`, фабрика [LoggerFactory](../logger-factory/index.md) создает логгер по умолчанию с форматтером `new LogFormatter($showArgs)`, где `$showArgs` — аргумент метода `LoggerFactory::createDefault`.

## Примеры

**Пример.** Код форматирует один и тот же стек вызовов двумя форматтерами — по умолчанию и с выводом аргументов. Код задает стек массивом в формате `debug_backtrace`, чтобы вывод не зависел от пути к файлу:

```php
<?php
use Bitrix\Main\Diag\LogFormatter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$trace = [
    [
        'file' => '/local/php_interface/init.php',
        'line' => 12,
        'class' => 'DemoUnitImporter',
        'type' => '->',
        'function' => 'import',
        'args' => ['kg', str_repeat('y', 20), ['g', 'mg'], null],
    ],
];

echo (new LogFormatter())->format('{trace}', ['trace' => $trace]);
echo (new LogFormatter(true, 10))->format('{trace}', ['trace' => $trace]);
```

Код выведет:

```text
#0: DemoUnitImporter->import(string, string, array, NULL)
	/local/php_interface/init.php:12
#0: DemoUnitImporter->import("kg", "yyyyy...yyyyy" (20), array(2), null)
	/local/php_interface/init.php:12
```

## Смотрите также

- [LogFormatter::format](format.md)
- [Logger::setFormatter](../logger/set-formatter.md)
