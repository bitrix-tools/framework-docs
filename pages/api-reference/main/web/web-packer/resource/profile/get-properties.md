---
title: Получить свойства модуля Profile::getProperties
description: Метод Profile::getProperties возвращает все свойства профиля массивом.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Profile::getProperties` возвращает все свойства профиля.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Resource\Profile`:

```php
public function getProperties()
```

## Возвращаемое значение

Массив `[код => значение]`. У нового профиля массив пустой.

## Особенности

- Метод возвращает свойства в порядке добавления.
- Сборка передает этот массив в JS вызовом `module.setProperties(…)` и только при подключенном расширении `ui.webpacker`.
- Метод не копирует значения: изменить профиль через результат нельзя, но объект внутри значения останется тем же.

## Примеры

**Пример.** Код выводит свойства профиля и свойства нового профиля:

```php
<?php
use Bitrix\Main\Web\WebPacker\Resource\Profile;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$profile = (new Profile())
    ->setProperty('color', 'red')
    ->setProperty('size', 2);

echo json_encode($profile->getProperties()) . PHP_EOL;
echo json_encode((new Profile())->getProperties()) . PHP_EOL;
```

Код выведет:

```text
{"color":"red","size":2}
[]
```

## Смотрите также

- [Profile::setProperty](set-property.md)
- [Profile::getProperty](get-property.md)
