---
title: Получить объект парсера Parser::getInstance
description: Статический метод Parser::getInstance возвращает единственный объект парсера телефонных номеров. Конструктор класса защищен.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `Parser::getInstance` возвращает объект парсера телефонных номеров. Конструктор класса защищен, поэтому создать объект через `new` нельзя.

Сигнатура метода в классе `Bitrix\Main\PhoneNumber\Parser`:

```php
public static function getInstance()
```

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\PhoneNumber\Parser`. При первом вызове метод создает объект, следующие вызовы возвращают тот же объект.

## Примеры

**Пример.** Код получает парсер дважды и сравнивает объекты:

```php
<?php
use Bitrix\Main\PhoneNumber\Parser;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$parser = Parser::getInstance();

var_dump($parser === Parser::getInstance());
```

Код выведет `bool(true)`.

## Смотрите также

- [Parser::parse](parse.md)
- [Parser::getValidNumberPattern](get-valid-number-pattern.md)
