---
title: Получить общий объект Dispatcher::instance
description: Статический метод Dispatcher::instance возвращает общий объект класса и создает его при первом вызове.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `Dispatcher::instance` возвращает общий объект класса. Первый вызов создает объект, следующие вызовы возвращают тот же.

Сигнатура метода в классе `Bitrix\Main\UserField\Dispatcher`:

```php
public static function instance()
```

## Возвращаемое значение

Метод возвращает объект `Dispatcher`. Объект хранится в статическом свойстве класса и общий для всего запроса.

## Особенности

- Через `instance()` работают серверные скрипты ядра. Скрипт `main/tools/uf.php` получает объект этим методом и обрабатывает запрос интерфейса.
- Накопленные поля, ошибки и объект вывода живут в общем объекте до вызова [getResult](get-result.md). Код, который вызывает `instance()` в разных местах, работает с одним состоянием.
- Объект, созданный конструктором [__construct](construct.md), не связан с общим. Подмена менеджера подписей или объекта вывода в нем не видна остальному коду.

## Примеры

**Пример.** Код получает общий объект дважды и сравнивает ссылки:

```php
<?php
use Bitrix\Main\UserField\Dispatcher;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$first = Dispatcher::instance();
$second = Dispatcher::instance();

var_dump($first === $second);
```

Код выведет `bool(true)`.

## Смотрите также

- [__construct](construct.md)
- [getSignatureManager](get-signature-manager.md)
