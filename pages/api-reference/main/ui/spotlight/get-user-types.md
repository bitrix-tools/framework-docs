---
title: Получить список типов пользователей Spotlight::getUserTypes
description: Статический метод Spotlight::getUserTypes возвращает массив типов пользователей, которые принимает setUserType.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `Spotlight::getUserTypes` возвращает все типы пользователей, которые принимает метод [setUserType](set-user-type.md).

Сигнатура метода в классе `Bitrix\Main\UI\Spotlight`:

```php
public static function getUserTypes()
```

## Возвращаемое значение

Метод возвращает массив значений констант `USER_TYPE_*`, `string[]`.

## Примеры

**Пример.** Код выводит допустимые типы:

```php
<?php
use Bitrix\Main\UI\Spotlight;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo implode(' ', Spotlight::getUserTypes());
```

Код выведет `OLD NEW ALL`.

## Смотрите также

- [Spotlight::setUserType](set-user-type.md)
- [Spotlight::getUserType](get-user-type.md)
