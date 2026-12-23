---
title: Создать политику по уровню безопасности RulesCollection::createByPreset
description: 'Статический метод RulesCollection::createByPreset создает политику безопасности с готовым уровнем: по умолчанию, низким, средним или высоким.'
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `RulesCollection::createByPreset` создает политику с готовым уровнем безопасности. С такой политикой можно сравнить политику пользователя.

Сигнатура метода в классе `Bitrix\Main\Authentication\Policy\RulesCollection`:

```php
public static function createByPreset($preset = self::PRESET_DEFAULT)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| preset | `int` | Уровень безопасности — константа класса `RulesCollection`. По умолчанию — `RulesCollection::PRESET_DEFAULT` |

### Уровни безопасности {#presets}

| Константа | Значение | Уровень |
| --- | --- | --- |
| `RulesCollection::PRESET_DEFAULT` | `0` | Значения по умолчанию |
| `RulesCollection::PRESET_LOW` | `1` | Низкий |
| `RulesCollection::PRESET_MIDDLE` | `2` | Средний |
| `RulesCollection::PRESET_HIGH` | `3` | Высокий |

## Возвращаемое значение

Метод возвращает новый объект `RulesCollection`.

## Особенности

- Каждый следующий уровень включает требования предыдущего и ужесточает их.
- Метод заменяет значение по умолчанию, только если значение уровня строже. Например, время жизни сессии по умолчанию зависит от настройки PHP `session.gc_maxlifetime`. Если оно уже меньше значения уровня, оно не изменится.
- Метод не меняет политику групп пользователей.

## Примеры

**Пример.** Код создает политики двух уровней и сравнивает минимальную длину пароля:

```php
<?php
use Bitrix\Main\Authentication\Policy\RulesCollection;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$default = RulesCollection::createByPreset();
$high = RulesCollection::createByPreset(RulesCollection::PRESET_HIGH);

echo $default->getPasswordLength() . ' ' . $high->getPasswordLength();
```

Код выведет `6 10`.

## Смотрите также

- [RulesCollection::compare](compare.md)
- [Получить политику безопасности](../../../../../cms-basics/user-groups.md#get-policy)
