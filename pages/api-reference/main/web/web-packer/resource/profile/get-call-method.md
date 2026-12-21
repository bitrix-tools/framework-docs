---
title: Получить метод вызова Profile::getCallMethod
description: Метод Profile::getCallMethod возвращает имя метода, который сборка вызывает в конце модуля; у нового профиля это пустая строка.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Profile::getCallMethod` возвращает метод, который сборка вызывает в конце модуля.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Resource\Profile`:

```php
public function getCallMethod()
```

## Возвращаемое значение

| Значение | Когда |
| --- | --- |
| `string` | Заданный метод вызова, например `window.demoInit` |
| `string` | Пустая строка, если метод не задавали |

## Особенности

- У нового профиля значение — пустая строка, а не `null`.
- Пока метод не задан, сборка вызов в конце модуля не пишет.
- Сборка дописывает к методу параметры из [getCallParameter](get-call-parameter.md) и точку с запятой.

## Примеры

**Пример.** Код выводит метод у нового профиля, у профиля из конструктора и после сеттера:

```php
<?php
use Bitrix\Main\Web\WebPacker\Resource\Profile;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_dump((new Profile())->getCallMethod());
echo (new Profile('window.demoInit'))->getCallMethod() . PHP_EOL;
echo (new Profile())->setCallMethod('window.demoInit')->getCallMethod() . PHP_EOL;
```

Код выведет:

```text
string(0) ""
window.demoInit
window.demoInit
```

## Смотрите также

- [Profile::setCallMethod](set-call-method.md)
- [Profile::getCallParameter](get-call-parameter.md)
