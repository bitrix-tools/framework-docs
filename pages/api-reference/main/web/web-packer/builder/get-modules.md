---
title: Получить модули сборки Builder::getModules
description: Метод Builder::getModules возвращает модули сборки, превращая строки расширений в объекты Module с пакетом ресурсов и профилем.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Builder::getModules` возвращает модули сборки. Строки расширений, добавленные методом [addExtension](add-extension.md), он превращает в объекты [Module](../module/index.md).

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Builder`:

```php
public function getModules()
```

## Возвращаемое значение

Массив объектов `Bitrix\Main\Web\WebPacker\Module` в порядке добавления. Ключи массива не перенумеровываются: модуль, добавленный вторым, останется под ключом `1`.

## Особенности

- Пакет модуля собирается из ресурсов расширения: пути раскладываются по типам, а путь с неизвестным расширением пропускается.
- Профиль модуля заполняется из ключа `webpacker` в опциях расширения: свойства, режим всех языков, camelCase для кодов фраз, удаляемые префиксы и метод вызова. Как это устроено — на странице [Profile](../resource/profile/index.md).
- Расширение `ui.webpacker` пропускается, если его не добавили явно: без ядра загрузчика модуль ядра в пакет не нужен.
- Одно и то же расширение не дублируется: повторный [addExtension](add-extension.md) не создает второй модуль.
- Преобразование выполняется при первом вызове и запоминается: строки в списке заменяются объектами, поэтому следующий вызов ресурсы заново не читает.
- Метод вызывают [getModule](get-module.md), [stringify](stringify.md) и [build](build.md).

## Примеры

**Пример.** Код добавляет модуль и расширение и выводит модули сборки:

```php
<?php
use Bitrix\Main\Web\WebPacker\Builder;
use Bitrix\Main\Web\WebPacker\Module;
use Bitrix\Main\Web\WebPacker\Resource\JsAsset;
use Bitrix\Main\Web\WebPacker\Resource\Package;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$package = (new Package())->addAsset((new JsAsset())->setContent("console.log('demo');"));

$builder = (new Builder())
    ->addModule(new Module('demo.module', $package))
    ->addExtension('main.core', false);

foreach ($builder->getModules() as $module)
{
    echo $module->getName() . PHP_EOL;
}

var_dump(count($builder->getModules()));
```

Код выведет:

```text
demo.module
main.core.minimal
int(2)
```

## Смотрите также

- [Builder::getModule](get-module.md)
- [Builder::addExtension](add-extension.md)
- [Profile — профиль модуля в сборке](../resource/profile/index.md)
