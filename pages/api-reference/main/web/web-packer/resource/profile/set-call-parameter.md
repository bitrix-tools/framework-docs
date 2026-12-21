---
title: Задать параметры вызова Profile::setCallParameter
description: Метод Profile::setCallParameter задает параметры вызова метода в конце модуля и возвращает текущий профиль.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Profile::setCallParameter` задает параметры, с которыми сборка вызывает метод в конце модуля.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Resource\Profile`:

```php
public function setCallParameter(array $callParameter)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| callParameter\* | `array` | Параметры вызова. В JS уходят объектом |

## Возвращаемое значение

Текущий объект профиля — для цепочки вызовов.

## Особенности

- Тип параметра объявлен массивом: передать строку или число нельзя, PHP вызовет `\TypeError`.
- Ключи массива сохраняются: сборка кодирует массив в JSON и передает его как один аргумент.
- Пустой массив сборка передает как `{}`, а не как `[]`: вызов получает пустой объект.
- Параметры без метода вызова в JS не попадают.

## Примеры

**Пример.** Код задает параметры и проверяет, что вызов без параметров получает `{}`:

```php
<?php
use Bitrix\Main\Web\WebPacker\Builder;
use Bitrix\Main\Web\WebPacker\Module;
use Bitrix\Main\Web\WebPacker\Resource\JsAsset;
use Bitrix\Main\Web\WebPacker\Resource\Package;
use Bitrix\Main\Web\WebPacker\Resource\Profile;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$empty = (new Profile())->setCallMethod('window.demoInit');
echo json_encode($empty->getCallParameter()) . PHP_EOL;

$profile = (new Profile())->setCallMethod('window.demoInit');
$profile->setCallParameter(['color' => 'red']);
echo json_encode($profile->getCallParameter()) . PHP_EOL;

$package = (new Package())->addAsset((new JsAsset())->setContent("console.log('demo');"));
$js = (new Builder())
    ->addModule(new Module('demo.module', $package, $empty))
    ->addExtension('ui.webpacker', false)
    ->stringify();

var_dump(str_contains($js, 'window.demoInit({});'));
```

Код выведет:

```text
[]
{"color":"red"}
bool(true)
```

## Смотрите также

- [Profile::getCallParameter](get-call-parameter.md)
- [Profile::setCallMethod](set-call-method.md)
