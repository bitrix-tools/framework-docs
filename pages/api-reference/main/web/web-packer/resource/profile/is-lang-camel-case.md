---
title: Проверить camelCase кодов фраз Profile::isLangCamelCase
description: Метод Profile::isLangCamelCase сообщает, включен ли перевод кодов языковых фраз в camelCase.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Profile::isLangCamelCase` проверяет, включен ли перевод кодов фраз в camelCase.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Resource\Profile`:

```php
public function isLangCamelCase()
```

## Возвращаемое значение

| Значение | Когда |
| --- | --- |
| `true` | Режим включили методом [useLangCamelCase](use-lang-camel-case.md) с непустым значением |
| `false` | Режим не включали или выключили значением `'0'` |

## Особенности

- У нового профиля метод возвращает `false`.
- Метод читает только флаг профиля: ресурсы и их фразы он не смотрит.
- Значение использует сборка: с ним она вызывает [LangAsset::toCamelCase](../lang-asset/to-camel-case.md).

## Примеры

**Пример.** Код проверяет флаг до и после включения:

```php
<?php
use Bitrix\Main\Web\WebPacker\Resource\Profile;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_dump((new Profile())->isLangCamelCase());
var_dump((new Profile())->useLangCamelCase(true)->isLangCamelCase());
var_dump((new Profile())->useLangCamelCase(false)->isLangCamelCase());
```

Код выведет:

```text
bool(false)
bool(true)
bool(false)
```

## Смотрите также

- [Profile::useLangCamelCase](use-lang-camel-case.md)
- [LangAsset::toCamelCase](../lang-asset/to-camel-case.md)
