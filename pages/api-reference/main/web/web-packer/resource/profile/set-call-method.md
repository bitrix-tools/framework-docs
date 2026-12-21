---
title: Задать метод вызова Profile::setCallMethod
description: Метод Profile::setCallMethod задает метод, который сборка вызывает в конце модуля, и возвращает текущий профиль.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Profile::setCallMethod` задает метод, который сборка вызовет в конце модуля.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Resource\Profile`:

```php
public function setCallMethod($callMethod)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| callMethod\* | `string` | Имя метода в JS, например `window.demoInit` |

## Возвращаемое значение

Текущий объект профиля — для цепочки вызовов.

## Особенности

- Значение сохраняется как есть: метод его не проверяет и к строке не приводит. Ошибочное имя проявится в браузере, а не при сборке.
- Вызов дописывается в конец модуля: после скриптов модуля и после вызовов ресурсов.
- Если параметры не задавали, сборка вызовет метод с `{}`.
- Строка вызова заканчивается точкой с запятой, поэтому имя метода пишут с объектом: `window.demoInit`, а не `demoInit`.

## Примеры

**Пример.** Код задает метод с параметрами и проверяет строку вызова в собранном пакете:

```php
<?php
use Bitrix\Main\Web\WebPacker\Builder;
use Bitrix\Main\Web\WebPacker\Module;
use Bitrix\Main\Web\WebPacker\Resource\JsAsset;
use Bitrix\Main\Web\WebPacker\Resource\Package;
use Bitrix\Main\Web\WebPacker\Resource\Profile;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$profile = (new Profile())
    ->setCallMethod('window.demoInit')
    ->setCallParameter(['color' => 'red']);

$package = (new Package())->addAsset((new JsAsset())->setContent("console.log('demo');"));

$js = (new Builder())
    ->addModule(new Module('demo.module', $package, $profile))
    ->addExtension('ui.webpacker', false)
    ->stringify();

var_dump(str_contains($js, 'window.demoInit({"color":"red"});'));
```

Код выведет:

```text
bool(true)
```

## Смотрите также

- [Profile::getCallMethod](get-call-method.md)
- [Profile::setCallParameter](set-call-parameter.md)
