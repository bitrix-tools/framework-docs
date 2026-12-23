---
title: Получить параметр поля Field::getParameter
description: Метод Field::getParameter возвращает значение параметра поля по ключу. Отсутствующий ключ метод не проверяет, поэтому сначала вызывают Field::hasParameter.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Field::getParameter` возвращает значение параметра поля по ключу.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Field`:

```php
public function getParameter($name)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Имя параметра |

Сигнатура PHP не объявляет тип `name`.

## Возвращаемое значение

Метод возвращает значение параметра в том виде, в котором его записали.

## Особенности

- Метод читает ключ без проверки. Если ключа нет, метод возвращает `null` и PHP выдает предупреждение о неопределенном ключе массива.
- Перед чтением вызовите [hasParameter](has-parameter.md). Метод проверяет ключ через `array_key_exists` и предупреждения не вызывает.
- Значение по умолчанию метод не подставляет.

## Примеры

**Пример.** Код проверяет ключ и читает параметр:

```php
<?php
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = (new StringField('DEMO_CODE'))->setParameter('demo_size', 32);

if ($field->hasParameter('demo_size'))
{
    echo $field->getParameter('demo_size');
}
```

Код выведет:

```text
32
```

## Смотрите также

- [Field::setParameter](set-parameter.md)
- [Field::hasParameter](has-parameter.md)
