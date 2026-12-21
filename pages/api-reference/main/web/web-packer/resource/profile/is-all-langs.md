---
title: Проверить режим всех языков Profile::isAllLangs
description: Метод Profile::isAllLangs сообщает, читает ли сборка языковые фразы для всех языков.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Profile::isAllLangs` проверяет, включено ли чтение фраз для всех языков.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Resource\Profile`:

```php
public function isAllLangs()
```

## Возвращаемое значение

| Значение | Когда |
| --- | --- |
| `true` | Режим включили методом [useAllLangs](use-all-langs.md) |
| `false` | Режим не включали |

## Особенности

- У нового профиля метод возвращает `false`.
- Значение сборка передает в [LangAsset::useAllLangs](../lang-asset/use-all-langs.md) каждого языкового ресурса модуля.
- Ресурс с заданным массивом фраз режим не меняет: такой ресурс всегда отдает фразы под текущим языком.

## Примеры

**Пример.** Код проверяет флаг до и после включения:

```php
<?php
use Bitrix\Main\Web\WebPacker\Resource\Profile;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_dump((new Profile())->isAllLangs());
var_dump((new Profile())->useAllLangs(true)->isAllLangs());
var_dump((new Profile())->useAllLangs(false)->isAllLangs());
```

Код выведет:

```text
bool(false)
bool(true)
bool(false)
```

## Смотрите также

- [Profile::useAllLangs](use-all-langs.md)
- [LangAsset::useAllLangs](../lang-asset/use-all-langs.md)
