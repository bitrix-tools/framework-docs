---
title: Включить camelCase для кодов фраз Profile::useLangCamelCase
description: Метод Profile::useLangCamelCase включает перевод кодов языковых фраз в camelCase при сборке пакета.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Profile::useLangCamelCase` включает перевод кодов языковых фраз в camelCase. Сборка применяет его к фразам [LangAsset](../lang-asset/index.md).

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Resource\Profile`:

```php
public function useLangCamelCase($use)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| use\* | `bool` | Включить camelCase для кодов фраз |

## Возвращаемое значение

Текущий объект профиля — для цепочки вызовов.

## Особенности

- Значение приводится к `bool`: строка `'0'` выключает режим, `'1'` и непустая строка включают.
- Переводит коды метод [LangAsset::toCamelCase](../lang-asset/to-camel-case.md): `TZ_LOCAL_TIME` после удаления префиксов становится `localTime`.
- Порядок применения: сначала [deleteLangPrefixes](delete-lang-prefixes.md), затем camelCase.
- Режим действует только при профиле у модуля: без него фразы в пакет не попадают.
- Прочитать значение можно методом [isLangCamelCase](is-lang-camel-case.md).

## Примеры

**Пример.** Код включает режим, проверяет приведение к `bool` и смотрит код фразы в собранном пакете:

```php
<?php
use Bitrix\Main\Web\WebPacker\Builder;
use Bitrix\Main\Web\WebPacker\Module;
use Bitrix\Main\Web\WebPacker\Resource\LangAsset;
use Bitrix\Main\Web\WebPacker\Resource\Package;
use Bitrix\Main\Web\WebPacker\Resource\Profile;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_dump((new Profile())->isLangCamelCase());
var_dump((new Profile())->useLangCamelCase('1')->isLangCamelCase());
var_dump((new Profile())->useLangCamelCase('0')->isLangCamelCase());

$profile = (new Profile())->useLangCamelCase(true)->deleteLangPrefixes(['tz_']);
$package = (new Package())
    ->addAsset(new LangAsset('/bitrix/modules/main/classes/general/time.php'));

$js = (new Builder())
    ->addModule(new Module('demo.module', $package, $profile))
    ->addExtension('ui.webpacker', false)
    ->stringify();

var_dump(str_contains($js, '"localTime"'));
```

Код выведет:

```text
bool(false)
bool(true)
bool(false)
bool(true)
```

## Смотрите также

- [Profile::isLangCamelCase](is-lang-camel-case.md)
- [LangAsset::toCamelCase](../lang-asset/to-camel-case.md)
