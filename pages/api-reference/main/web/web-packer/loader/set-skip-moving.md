---
title: Запретить перенос скрипта Loader::setSkipMoving
description: Метод Loader::setSkipMoving добавляет тегу атрибут data-skip-moving, и ядро оставляет скрипт на месте, а не переносит его в конец страницы.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Loader::setSkipMoving` помечает тег скрипта так, что ядро не переносит его в конец страницы при выводе.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Loader`:

```php
public function setSkipMoving($skip)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| skip\* | `bool` | `true` — не переносить скрипт, `false` — переносить. Значение приводится к логическому |

## Возвращаемое значение

Текущий объект. Это позволяет собрать вызовы цепочкой.

## Особенности

- При `true` метод добавляет к тегу атрибут `data-skip-moving="true"`. Он добавляется к набору из [setTagAttributes](set-tag-attributes.md). Если в наборе уже есть `data-skip-moving`, его значение заменяется на `true`.
- Перенос скриптов делает метод `Asset::moveJsToBody` в пространстве имен `Bitrix\Main\Page`: теги с `data-skip-moving` в атрибутах он пропускает.
- Сам загрузчик перенос не выполняет: метод только помечает тег, а переносом занимается ядро при выводе страницы.
- По умолчанию перенос разрешен, и атрибута в теге нет. Ядро переносит скрипты, только если в настройках главного модуля включена опция `move_js_to_body`, и не делает этого в административном разделе.

## Примеры

**Пример.** Код выводит тег до и после включения режима:

```php
<?php
use Bitrix\Main\Web\WebPacker\Loader;
use Bitrix\Main\Web\WebPacker\Output\File;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$loader = new Loader(new File());

echo $loader->getString(), PHP_EOL;

$loader->setSkipMoving(true);

echo $loader->getString(), PHP_EOL;
```

Код выведет:

```text
<script>

</script>
<script data-skip-moving="true">

</script>
```

Пустая строка внутри тега — код загрузки: файл у пустого вывода не сохранен.

## Смотрите также

- [Задать атрибуты тега Loader::setTagAttributes](set-tag-attributes.md)
- [Получить тег скрипта Loader::getString](get-string.md)
