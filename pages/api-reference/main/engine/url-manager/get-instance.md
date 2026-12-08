---
title: Получить объект UrlManager::getInstance
description: Метод UrlManager::getInstance возвращает единственный объект класса UrlManager.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UrlManager::getInstance` возвращает объект класса. Первый вызов создает объект, следующие возвращают тот же. Конструктор класса закрыт, поэтому другого способа получить объект нет.

Сигнатура метода в классе `Bitrix\Main\Engine\UrlManager`:

```php
public static function getInstance()
```

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\Engine\UrlManager`.

## Примеры

**Пример.** Код получает объект дважды и сравнивает результаты:

```php
<?php
use Bitrix\Main\Engine\UrlManager;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$urlManager = UrlManager::getInstance();

var_dump($urlManager === UrlManager::getInstance());
```

Код выведет `bool(true)`.

## Смотрите также

- [UrlManager::create](create.md)
