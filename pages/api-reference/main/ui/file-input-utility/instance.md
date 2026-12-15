---
title: Получить общий объект FileInputUtility::instance
description: Статический метод FileInputUtility::instance возвращает общий для запроса объект FileInputUtility.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `FileInputUtility::instance` возвращает общий объект класса. При первом вызове метод создает объект, при следующих возвращает его же.

Сигнатура метода в классе `Bitrix\Main\UI\FileInputUtility`:

```php
public static function instance()
```

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\UI\FileInputUtility`.

## Особенности

- Данные о полях и файлах лежат в сессии, а не в объекте. Поэтому объект, который создали через [new](construct.md), видит те же поля и файлы.
- Если наследник не объявит свое статическое свойство `$instance`, он использует свойство базового класса. Тогда после вызова `FileInputUtility::instance()` метод `instance` наследника вернет объект базового класса.

## Примеры

**Пример.** Код дважды получает объект и сравнивает результаты:

```php
<?php
use Bitrix\Main\UI\FileInputUtility;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_dump(FileInputUtility::instance() === FileInputUtility::instance());
```

Код выведет `bool(true)`.

## Смотрите также

- [FileInputUtility::registerControl](register-control.md)
- [FileInputUtility::checkFiles](check-files.md)
