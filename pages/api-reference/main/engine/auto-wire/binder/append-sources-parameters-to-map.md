---
title: Добавить источник параметров Binder::appendSourcesParametersToMap
description: Метод Binder::appendSourcesParametersToMap добавляет массив параметров в конец списка источников. Значения из него Binder берет, только если их нет в прежних источниках.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Binder::appendSourcesParametersToMap` добавляет один источник параметров в конец списка. Объект `Binder` просматривает источники по порядку, поэтому проверяет новый источник последним.

Сигнатура метода в классе `Bitrix\Main\Engine\AutoWire\Binder`:

```php
public function appendSourcesParametersToMap(array $parameter)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| parameter\* | `array` | Задает источник — массив, ключи которого — имена параметров, например `['id' => 5]` |

## Возвращаемое значение

Метод возвращает тот же объект `Binder`.

## Особенности

- Метод принимает только массив. Объект `ArrayAccess` в список источников передавайте методом [setSourcesParametersToMap](set-sources-parameters-to-map.md).
- Если источники не задавали, метод создает список из одного источника.
- Используйте метод для значений по умолчанию, которые уступают параметрам из прежних источников.

## Примеры

**Пример.** Значение `limit` из добавленного источника не заменяет значение из первого. Значение `sort` есть только в добавленном источнике:

```php
<?php
use Bitrix\Main\Engine\AutoWire\Binder;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$binder =
    Binder::buildForFunction(
        static function (int $limit, string $sort): string
        {
            return $limit . ' ' . $sort;
        }
    )
        ->setSourcesParametersToMap([['limit' => 20]])
        ->appendSourcesParametersToMap(['limit' => 10, 'sort' => 'name'])
;

echo $binder->invoke();
```

Код выведет `20 name`.

## Смотрите также

- [Binder::setSourcesParametersToMap](set-sources-parameters-to-map.md)
- [Binder::getSourcesParametersToMap](get-sources-parameters-to-map.md)
