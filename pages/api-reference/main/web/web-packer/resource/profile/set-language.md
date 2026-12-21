---
title: Задать язык модуля Profile::setLanguage
description: Метод Profile::setLanguage задает язык, который сборка пишет в поле module.language; фразы при этом читаются для текущего языка.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Profile::setLanguage` задает язык модуля. Сборка пишет его в JS как `module.language`.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Resource\Profile`:

```php
public function setLanguage($language)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| language\* | `string`<br>`null` | Код языка, например `en` |

## Возвращаемое значение

Текущий объект профиля — для цепочки вызовов.

## Особенности

- Язык меняет только поле `module.language`: фразы в `module.messages` читаются для текущего языка портала. Чтобы получить фразы другого языка, включают [useAllLangs](use-all-langs.md).
- Значение сохраняется как есть: метод не проверяет, что язык установлен на портале.
- Без заданного языка сборка подставляет текущий язык портала.

## Примеры

**Пример.** Код задает язык и проверяет, что поле языка изменилось, а фразы остались на текущем языке:

```php
<?php
use Bitrix\Main\Web\WebPacker\Builder;
use Bitrix\Main\Web\WebPacker\Module;
use Bitrix\Main\Web\WebPacker\Resource\LangAsset;
use Bitrix\Main\Web\WebPacker\Resource\Package;
use Bitrix\Main\Web\WebPacker\Resource\Profile;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$profile = (new Profile())->setLanguage('en');
echo $profile->getLanguage() . PHP_EOL;

$package = (new Package())
    ->addAsset(new LangAsset('/bitrix/modules/main/classes/general/time.php'));

$js = (new Builder())
    ->addModule(new Module('demo.module', $package, $profile))
    ->addExtension('ui.webpacker', false)
    ->stringify();

var_dump(str_contains($js, 'module.language = "en";'));
var_dump(str_contains($js, '"tz_local_time"'));
```

Код выведет:

```text
en
bool(true)
bool(true)
```

## Смотрите также

- [Profile::getLanguage](get-language.md)
- [Profile::useAllLangs](use-all-langs.md)
