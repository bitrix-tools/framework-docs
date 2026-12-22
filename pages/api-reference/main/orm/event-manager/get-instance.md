---
title: 'Получить объект ORM\EventManager::getInstance'
description: 'Метод ORM\EventManager::getInstance возвращает единственный объект ORM\EventManager и создает его при первом вызове.'
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ORM\EventManager::getInstance` возвращает объект класса. Конструктор класса защищенный, поэтому код получает объект `ORM\EventManager` только этим методом.

Сигнатура метода в классе `Bitrix\Main\ORM\EventManager`:

```php
public static function getInstance()
```

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\ORM\EventManager`. При первом вызове метод создает объект, при следующих возвращает тот же объект.

Этот объект отличается от объекта, который возвращает метод [Bitrix\Main\EventManager::getInstance](../../event-manager/get-instance.md). Методы `ORM\EventManager` сами получают объект `Bitrix\Main\EventManager` и передают ему вызов.

## Примеры

**Пример.** Код получает объект дважды и проверяет, что это один объект:

```php
<?php
use Bitrix\Main\ORM\EventManager;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$first = EventManager::getInstance();
$second = EventManager::getInstance();

var_dump($first === $second);
var_dump($first instanceof \Bitrix\Main\EventManager);
```

Код выведет:

```text
bool(true)
bool(false)
```

Класс `ORM\EventManager` не наследует `Bitrix\Main\EventManager`.

## Смотрите также

- [ORM\EventManager::addEventHandler](add-event-handler.md)
- [Bitrix\Main\EventManager::getInstance](../../event-manager/get-instance.md)
