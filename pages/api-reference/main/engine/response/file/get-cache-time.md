---
title: Получить время кеширования File::getCacheTime
description: Метод File::getCacheTime возвращает число секунд, на которое браузер может кешировать файл. По умолчанию — 0.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `File::getCacheTime` возвращает число секунд, на которое браузер может кешировать файл. Метод [setCacheTime](set-cache-time.md) задает это значение.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\File`:

```php
public function getCacheTime()
```

## Возвращаемое значение

Метод возвращает целое число. По умолчанию — `0`, и браузер не кеширует файл.

## Примеры

**Пример.** Код задает время кеширования в один час и выводит его:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Engine\Response\File;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$response = new File(Application::getDocumentRoot() . '/upload/export/units.csv');

echo $response->getCacheTime() . PHP_EOL;
echo $response->setCacheTime(3600)->getCacheTime();
```

Код выведет:

```text
0
3600
```

## Смотрите также

- [File::setCacheTime](set-cache-time.md)
