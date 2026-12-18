---
title: Получить эпилог темы EventMessageThemeCompiler::getThemeEpilog
description: Метод EventMessageThemeCompiler::getThemeEpilog возвращает PHP-код эпилога темы. Если эпилог не задан, метод возвращает NULL.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EventMessageThemeCompiler::getThemeEpilog` возвращает код эпилога темы, который записал конструктор или [setThemeEpilog](set-theme-epilog.md).

Сигнатура метода в классе `Bitrix\Main\Mail\EventMessageThemeCompiler`:

```php
public function getThemeEpilog()
```

## Возвращаемое значение

Метод возвращает содержимое свойства `themeEpilog`. Если эпилог не задан, значение равно `null`.

## Примеры

**Пример.** Код читает эпилог до установки и после нее:

```php
<?php
use Bitrix\Main\Mail\EventMessageThemeCompiler;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$compiler = new EventMessageThemeCompiler(null, '<p>Тело письма</p>', false);

var_dump($compiler->getThemeEpilog());

$compiler->setThemeEpilog('<footer>Подвал письма</footer>');

echo $compiler->getThemeEpilog() . PHP_EOL;
```

Код выведет:

```text
NULL
<footer>Подвал письма</footer>
```

## Смотрите также

- [EventMessageThemeCompiler::setThemeEpilog](set-theme-epilog.md)
- [EventMessageThemeCompiler::getThemeProlog](get-theme-prolog.md)
