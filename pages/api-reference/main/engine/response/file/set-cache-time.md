---
title: Задать время кеширования File::setCacheTime
description: Метод File::setCacheTime задает число секунд, на которое браузер может кешировать файл. От значения зависит заголовок Cache-Control.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `File::setCacheTime` задает число секунд, на которое браузер может кешировать файл.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\File`:

```php
public function setCacheTime($cacheTime)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| cacheTime\* | `int` | Задает время кеширования в секундах. Метод приводит значение к целому числу |

## Возвращаемое значение

Метод возвращает текущий объект ответа.

## Особенности

От значения зависят заголовки, которые отправит метод `send`:

| Значение | Заголовки ответа |
| --- | --- |
| Больше нуля, например `3600` | `Cache-Control: private, max-age=3600, pre-check=3600`, а также `ETag` и `Last-Modified` по времени изменения файла |
| `0` или меньше нуля | `Cache-Control: no-cache, must-revalidate, post-check=0, pre-check=0` |

Если время кеширования больше нуля, метод `send` может отправить ответ со статусом `304 Not Modified` без файла. Так происходит, если браузер прислал заголовок `If-None-Match` с тем же `ETag`. Без заголовка `If-None-Match` метод сравнивает заголовок `If-Modified-Since` со временем изменения файла.

## Примеры

**Пример.** Код разрешает браузеру кешировать файл один день. Метод приводит строку к числу:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Engine\Response\File;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$response = new File(Application::getDocumentRoot() . '/upload/export/units.csv');
$response->setCacheTime('86400');

var_dump($response->getCacheTime());
```

Код выведет `int(86400)`.

## Смотрите также

- [File::getCacheTime](get-cache-time.md)
