---
title: Получить пролог темы EventMessageThemeCompiler::getThemeProlog
description: Метод EventMessageThemeCompiler::getThemeProlog возвращает PHP-код пролога темы. Если пролог не задан, метод возвращает NULL.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EventMessageThemeCompiler::getThemeProlog` возвращает код пролога темы, который записал конструктор или [setThemeProlog](set-theme-prolog.md).

Сигнатура метода в классе `Bitrix\Main\Mail\EventMessageThemeCompiler`:

```php
public function getThemeProlog()
```

## Возвращаемое значение

Метод возвращает содержимое свойства `themeProlog`. Если пролог не задан, значение равно `null`.

## Примеры

**Пример.** Код читает пролог до установки и после нее:

```php
<?php
use Bitrix\Main\Mail\EventMessageThemeCompiler;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$compiler = new EventMessageThemeCompiler(null, '<p>Тело письма</p>', false);

var_dump($compiler->getThemeProlog());

$compiler->setThemeProlog('<header>Шапка письма</header>');

echo $compiler->getThemeProlog() . PHP_EOL;
```

Код выведет:

```text
NULL
<header>Шапка письма</header>
```

## Смотрите также

- [EventMessageThemeCompiler::setThemeProlog](set-theme-prolog.md)
- [EventMessageThemeCompiler::getThemeEpilog](get-theme-epilog.md)
