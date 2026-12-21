---
title: Задать свойство модуля Profile::setProperty
description: Метод Profile::setProperty записывает свойство модуля, а при значении null или пустой строке удаляет его.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Profile::setProperty` задает свойство модуля. Свойства сборка передает загрузчику вызовом `module.setProperties(…)`.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Resource\Profile`:

```php
public function setProperty($name, $value)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Код свойства |
| value\* | `mixed` | Значение свойства. `null` и пустая строка удаляют свойство |

## Возвращаемое значение

Текущий объект профиля — для цепочки вызовов.

## Особенности

- Значение `null` и пустая строка удаляют свойство из профиля, а не записывают пустое значение.
- Значение сохраняется как есть: массив, число и `false` попадут в свойства без приведения к строке.
- Свойства передаются в JS только вместе с расширением `ui.webpacker`: без него сборка вызов `module.setProperties` не пишет.
- Порядок свойств в JS совпадает с порядком вызовов метода.

## Примеры

**Пример.** Код задает свойство, удаляет его значением `null` и пустой строкой:

```php
<?php
use Bitrix\Main\Web\WebPacker\Resource\Profile;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$profile = (new Profile())->setProperty('color', 'red');
echo json_encode($profile->getProperties()) . PHP_EOL;

$profile->setProperty('color', null);
echo json_encode($profile->getProperties()) . PHP_EOL;

$profile->setProperty('color', 'red')->setProperty('color', '');
echo json_encode($profile->getProperties()) . PHP_EOL;

var_dump($profile->setProperty('size', 2) === $profile);
```

Код выведет:

```text
{"color":"red"}
[]
[]
bool(true)
```

## Смотрите также

- [Profile::getProperty](get-property.md)
- [Profile::getProperties](get-properties.md)
