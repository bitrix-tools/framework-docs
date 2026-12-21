---
title: Включить все языки Profile::useAllLangs
description: Метод Profile::useAllLangs включает чтение языковых фраз для всех языков каталога lang при сборке пакета.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Profile::useAllLangs` включает чтение фраз для всех языков. Сборка передает значение в [LangAsset::useAllLangs](../lang-asset/use-all-langs.md) каждого языкового ресурса модуля.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Resource\Profile`:

```php
public function useAllLangs($use)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| use\* | `bool` | Читать фразы для всех языков |

## Возвращаемое значение

Текущий объект профиля — для цепочки вызовов.

## Особенности

- Значение приводится к `bool`.
- Список языков не задается: ресурс берет его из каталогов `/bitrix/modules/main/lang/`.
- С фразами нескольких языков `module.messages` становится вложенным объектом `[язык => фразы]`, а `module.languages` перечисляет языки.
- С одним языком объект остается плоским: сборка разворачивает единственный язык.
- Прочитать значение можно методом [isAllLangs](is-all-langs.md).

## Примеры

**Пример.** Код включает режим и проверяет поле языков в собранном пакете:

```php
<?php
use Bitrix\Main\Web\WebPacker\Builder;
use Bitrix\Main\Web\WebPacker\Module;
use Bitrix\Main\Web\WebPacker\Resource\LangAsset;
use Bitrix\Main\Web\WebPacker\Resource\Package;
use Bitrix\Main\Web\WebPacker\Resource\Profile;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_dump((new Profile())->isAllLangs());
var_dump((new Profile())->useAllLangs(true)->isAllLangs());

$package = (new Package())
    ->addAsset(new LangAsset('/bitrix/modules/main/classes/general/time.php'));

$js = (new Builder())
    ->addModule(new Module('demo.module', $package, (new Profile())->useAllLangs(true)))
    ->addExtension('ui.webpacker', false)
    ->stringify();

var_dump(str_contains($js, 'module.languages = ["en","ru"];'));
```

Код выведет:

```text
bool(false)
bool(true)
bool(true)
```

## Смотрите также

- [Profile::isAllLangs](is-all-langs.md)
- [LangAsset::useAllLangs](../lang-asset/use-all-langs.md)
