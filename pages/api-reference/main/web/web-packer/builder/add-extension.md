---
title: Добавить расширение в сборку Builder::addExtension
description: Метод Builder::addExtension добавляет расширение и по умолчанию его зависимости, а сборка превращает их в модули.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Builder::addExtension` добавляет в сборку расширение интерфейса — так же, как его подключают методом `Extension::load`. При сборке расширение превращается в [Module](../module/index.md) с ресурсами и профилем.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Builder`:

```php
public function addExtension($name, $appendDependencies = true)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Имя расширения, например `main.core` или `ui.buttons` |
| appendDependencies | `bool` | Добавить зависимости расширения. По умолчанию — `true`: метод берет их из `Extension::getDependencyList` |

## Возвращаемое значение

Текущий объект `Builder` — для цепочки вызовов.

## Особенности

- Имя расширения и его зависимости попадают в два списка сборки: в список расширений и в список модулей. Поэтому [hasCoreExtension](has-core-extension.md) видит `ui.webpacker`, даже если его добавили как зависимость.
- Из списка модулей убирается только расширение `ui.webpacker`: остальные, уже добавленные модули, повторно в список не попадают.
- Ядро загрузчика `ui.webpacker` стоит первым в списке модулей сборщика. [getModules](get-modules.md) превращает его в модуль, если расширение добавили методом `addExtension`, и пропускает, если не добавляли.
- Повторное добавление того же расширения не создает второй модуль: имена объединяются без повторов.
- Ресурсы расширения сборка раскладывает по типам сама: путь с расширением `.js` становится скриптом, `.css` — стилем, `.htm` — версткой, `.php` — языковым файлом. Пути других типов пропускаются.
- Настройки расширения из ключа `webpacker` его опций сборка переносит в профиль модуля: свойства, режим всех языков, camelCase для кодов фраз, удаляемые префиксы и метод вызова.
- `main.core` сборка заменяет на `main.core.minimal`: в пакет попадает минимальная сборка ядра.

## Примеры

**Пример.** Код добавляет расширение без зависимостей и с зависимостями и выводит число модулей в сборке:

```php
<?php
use Bitrix\Main\Web\WebPacker\Builder;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$withoutDependencies = (new Builder())->addExtension('ui.buttons', false);
var_dump(count($withoutDependencies->getModules()));

$withDependencies = (new Builder())->addExtension('ui.buttons');
var_dump(count($withDependencies->getModules()));

foreach ($withoutDependencies->getModules() as $module)
{
    echo $module->getName() . PHP_EOL;
}

$coreOnly = (new Builder())->addExtension('ui.webpacker', false);
var_dump(count($coreOnly->getModules()));

foreach ($coreOnly->getModules() as $module)
{
    echo $module->getName() . PHP_EOL;
}
```

Код выведет:

```text
int(1)
int(15)
ui.buttons
int(1)
ui.webpacker
```

## Смотрите также

- [Builder::hasCoreExtension](has-core-extension.md)
- [Builder::getModules](get-modules.md)
- [Module — модуль JS-пакета WebPacker](../module/index.md)
