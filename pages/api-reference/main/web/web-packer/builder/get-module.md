---
title: Получить модуль по имени Builder::getModule
description: Метод Builder::getModule находит модуль сборки по имени и возвращает null, если такого модуля нет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Builder::getModule` возвращает модуль сборки по имени.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Builder`:

```php
public function getModule($name)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Имя модуля — то, что передали в конструктор [Module](../module/construct.md), или имя расширения после преобразования |

## Возвращаемое значение

| Значение | Когда |
| --- | --- |
| `Bitrix\Main\Web\WebPacker\Module` | Модуль с таким именем есть в сборке |
| `null` | Модуля с таким именем нет |

## Особенности

- Метод сравнивает имена строго, оператором `===`: регистр важен.
- Поиск идет по результату [getModules](get-modules.md), поэтому строки расширений к этому моменту уже превращены в модули, а `main.core` называется `main.core.minimal`.
- Из двух модулей с одинаковым именем метод вернет первый.

## Примеры

**Пример.** Код ищет добавленный модуль и модуль, которого в сборке нет:

```php
<?php
use Bitrix\Main\Web\WebPacker\Builder;
use Bitrix\Main\Web\WebPacker\Module;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$builder = (new Builder())->addModule(new Module('demo.module'));

var_dump($builder->getModule('demo.module')->getName());
var_dump($builder->getModule('Demo.Module'));
var_dump($builder->getModule('demo.nope'));
```

Код выведет:

```text
string(11) "demo.module"
NULL
NULL
```

## Смотрите также

- [Builder::getModules](get-modules.md)
- [Module — модуль JS-пакета WebPacker](../module/index.md)
