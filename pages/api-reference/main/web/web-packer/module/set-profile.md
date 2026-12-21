---
title: Задать профиль сборки Module::setProfile
description: Метод Module::setProfile задает модулю профиль сборки и возвращает модуль для цепочки вызовов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Module::setProfile` задает модулю профиль сборки [Resource\Profile](../resource/profile/index.md).

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Module`:

```php
public function setProfile(Resource\Profile $profile)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| profile\* | [Bitrix\Main\Web\WebPacker\Resource\Profile](../resource/profile/index.md) | Профиль сборки модуля |

## Возвращаемое значение

Текущий модуль. Это позволяет собрать модуль цепочкой вызовов.

## Особенности

- Метод заменяет прежний профиль целиком.
- Тип параметра проверяет сигнатура метода: другой объект вызовет ошибку `\TypeError`.

## Примеры

**Пример.** Код задает модулю профиль и проверяет, что метод вернул именно его:

```php
<?php
use Bitrix\Main\Web\WebPacker\Module;
use Bitrix\Main\Web\WebPacker\Resource\Profile;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$module = (new Module('demo.module'))->setProfile(new Profile());

var_export($module->getProfile() instanceof Profile);
```

Код выведет:

```text
true
```

## Смотрите также

- [Module::getProfile](get-profile.md)
