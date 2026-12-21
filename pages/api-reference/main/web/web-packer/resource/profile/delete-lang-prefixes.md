---
title: Задать префиксы кодов фраз Profile::deleteLangPrefixes
description: Метод Profile::deleteLangPrefixes задает префиксы, которые сборка убирает из кодов языковых фраз.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Profile::deleteLangPrefixes` задает префиксы, которые сборка убирает из кодов фраз. Убирает их метод [LangAsset::deletePrefixes](../lang-asset/delete-prefixes.md).

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Resource\Profile`:

```php
public function deleteLangPrefixes($prefixes)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| prefixes\* | `array` | Префиксы кодов, например `['TZ_']` |

## Возвращаемое значение

Текущий объект профиля — для цепочки вызовов.

## Особенности

- Значение сохраняется как есть: метод не проверяет тип и не приводит его к массиву.
- Префиксы сравниваются с учетом регистра, поэтому `tz_` коды `TZ_LOCAL_TIME` не меняет.
- Порядок применения: сначала префиксы, затем [camelCase](use-lang-camel-case.md), если он включен.
- Пустой список ничего не убирает.
- Прочитать значение можно методом [getDeleteLangPrefixes](get-delete-lang-prefixes.md).

## Примеры

**Пример.** Код задает префикс и смотрит код фразы в собранном пакете:

```php
<?php
use Bitrix\Main\Web\WebPacker\Builder;
use Bitrix\Main\Web\WebPacker\Module;
use Bitrix\Main\Web\WebPacker\Resource\LangAsset;
use Bitrix\Main\Web\WebPacker\Resource\Package;
use Bitrix\Main\Web\WebPacker\Resource\Profile;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$profile = (new Profile())->deleteLangPrefixes(['tz_']);
echo json_encode($profile->getDeleteLangPrefixes()) . PHP_EOL;

$package = (new Package())
    ->addAsset(new LangAsset('/bitrix/modules/main/classes/general/time.php'));

$js = (new Builder())
    ->addModule(new Module('demo.module', $package, $profile))
    ->addExtension('ui.webpacker', false)
    ->stringify();

var_dump(str_contains($js, '"local_time"'));
```

Код выведет:

```text
["tz_"]
bool(true)
```

## Смотрите также

- [Profile::getDeleteLangPrefixes](get-delete-lang-prefixes.md)
- [LangAsset::deletePrefixes](../lang-asset/delete-prefixes.md)
