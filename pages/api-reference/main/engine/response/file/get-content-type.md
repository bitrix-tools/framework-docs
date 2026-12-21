---
title: Получить MIME-тип ответа File::getContentType
description: Метод File::getContentType возвращает MIME-тип, который ответ передаст в заголовке Content-Type. По умолчанию — application/octet-stream.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `File::getContentType` возвращает MIME-тип, который ответ передаст в заголовке `Content-Type`.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\File`:

```php
public function getContentType()
```

## Возвращаемое значение

Метод возвращает MIME-тип, который передали в конструктор или в метод [setContentType](set-content-type.md). По умолчанию конструктор задает тип `application/octet-stream`.

Наследник [BFile](../b-file/index.md) по умолчанию берет тип из ключа `CONTENT_TYPE` описания файла.

Метод возвращает значение без изменений. Например, для `text/plain` клиент получит заголовок `Content-Type: text/plain;charset=UTF-8`, а метод вернет `text/plain`.

## Примеры

**Пример.** Код создает ответ без типа и выводит тип по умолчанию:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Engine\Response\File;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$response = new File(Application::getDocumentRoot() . '/upload/export/units.csv');

echo $response->getContentType();
```

Код выведет `application/octet-stream`.

## Смотрите также

- [File::setContentType](set-content-type.md)
