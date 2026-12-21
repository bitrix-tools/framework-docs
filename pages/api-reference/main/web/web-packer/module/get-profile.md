---
title: Получить профиль сборки Module::getProfile
description: Метод Module::getProfile возвращает профиль сборки модуля или null, если профиль не задавали.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Module::getProfile` возвращает профиль сборки модуля.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Module`:

```php
public function getProfile()
```

## Возвращаемое значение

| Значение | Когда |
| --- | --- |
| [Bitrix\Main\Web\WebPacker\Resource\Profile](../resource/profile/index.md) | Профиль задали в конструкторе или методом [setProfile](set-profile.md) |
| `null` | Профиль не задавали |

## Особенности

Профиль создают как обычный объект — `new Resource\Profile()` — или сборка получает его из настроек расширения. Метод отдает сам объект профиля, а не копию.

## Примеры

**Пример.** Код проверяет профиль у модуля с профилем и у модуля без него:

```php
<?php
use Bitrix\Main\Web\WebPacker\Module;
use Bitrix\Main\Web\WebPacker\Resource\Profile;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$withProfile = new Module('demo.module', null, new Profile());
$withoutProfile = new Module('demo.empty');

var_export($withProfile->getProfile() instanceof Profile);
echo PHP_EOL;
var_export($withoutProfile->getProfile());
```

Код выведет:

```text
true
NULL
```

## Смотрите также

- [Module::setProfile](set-profile.md)
