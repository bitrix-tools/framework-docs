---
title: Создать профиль Profile::__construct
description: Конструктор Profile принимает метод вызова и его параметры и задает их только при непустых значениях.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `Profile::__construct` создает профиль модуля. Значения по умолчанию: пустой метод вызова, пустой массив параметров, пустой массив свойств, язык не задан.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Resource\Profile`:

```php
public function __construct($callMethod = null, ?array $callParameter = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| callMethod | `string`<br>`null` | Метод, который вызывается в конце модуля. По умолчанию — `null` |
| callParameter | `array`<br>`null` | Параметры вызова. По умолчанию — `null` |

## Возвращаемое значение

Объект профиля.

## Особенности

- Метод вызова задается только при непустом значении: `null` и пустая строка оставляют значение по умолчанию.
- Параметры задаются так же: пустой массив в конструкторе ничего не меняет.
- Настройки языковых фраз конструктор не принимает: их задают методами [useAllLangs](use-all-langs.md), [useLangCamelCase](use-lang-camel-case.md) и [deleteLangPrefixes](delete-lang-prefixes.md).
- Профиль не обязателен: модуль без профиля собирается, но языковые фразы в пакет не попадают.

## Примеры

**Пример.** Код выводит значения профиля по умолчанию и профиля с методом вызова:

```php
<?php
use Bitrix\Main\Web\WebPacker\Resource\Profile;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$empty = new Profile();
var_dump($empty->getCallMethod());
echo json_encode($empty->getCallParameter()) . PHP_EOL;

$custom = new Profile('window.demoInit', ['color' => 'red']);
echo $custom->getCallMethod() . PHP_EOL;
echo json_encode($custom->getCallParameter()) . PHP_EOL;
```

Код выведет:

```text
string(0) ""
[]
window.demoInit
{"color":"red"}
```

## Смотрите также

- [Profile::setCallMethod](set-call-method.md)
- [Profile::setCallParameter](set-call-parameter.md)
