---
title: Задать атрибуты тега Loader::setTagAttributes
description: Метод Loader::setTagAttributes заменяет все атрибуты тега script, которые загрузчик выводит в методе getString.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Loader::setTagAttributes` задает атрибуты тега `<script>`, который возвращает [getString](get-string.md).

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Loader`:

```php
public function setTagAttributes(array $tagAttributes = [])
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| tagAttributes | `array` | Атрибуты в виде «имя => значение». Пустой массив — атрибутов нет |

## Возвращаемое значение

Текущий объект. Это позволяет собрать вызовы цепочкой.

## Особенности

- Метод заменяет весь набор атрибутов, а не дополняет его: атрибуты прошлого вызова в тег не попадают.
- Имена и значения экранируются функцией `htmlspecialcharsbx`, поэтому кавычки в значении приходят в тег как `&quot;`.
- Атрибут `data-skip-moving` от [setSkipMoving](set-skip-moving.md) добавляется к заданному набору при выводе тега.
- На код загрузки и на адрес файла атрибуты не влияют: их использует только [getString](get-string.md).

## Примеры

**Пример.** Код выводит тег с двумя атрибутами, а затем с одним — после замены набора:

```php
<?php
use Bitrix\Main\Web\WebPacker\Loader;
use Bitrix\Main\Web\WebPacker\Output\File;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$loader = (new Loader(new File()))
    ->setTagAttributes(['type' => 'text/javascript', 'data-name' => 'demo"quote']);

echo $loader->getString(), PHP_EOL;

$loader->setTagAttributes(['defer' => 'true']);

echo $loader->getString(), PHP_EOL;
```

Код выведет:

```text
<script type="text/javascript" data-name="demo&quot;quote">

</script>
<script defer="true">

</script>
```

## Смотрите также

- [Получить тег скрипта Loader::getString](get-string.md)
- [Запретить перенос скрипта Loader::setSkipMoving](set-skip-moving.md)
