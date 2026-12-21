---
title: Задать MIME-тип ответа File::setContentType
description: Метод File::setContentType задает MIME-тип для заголовка Content-Type. Если передать пустую строку, ядро определит тип по содержимому файла.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `File::setContentType` задает MIME-тип, который ответ передаст в заголовке `Content-Type`. Конструктор вызывает этот метод для типа из третьего аргумента.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\File`:

```php
public function setContentType($contentType)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| contentType\* | `string` | Задает MIME-тип, например `text/csv` или `image/png` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает текущий объект ответа.

## Особенности

- Метод сохраняет тип без проверки.
- Если передать пустую строку, метод `send` определит тип по содержимому файла. Например, для изображения PNG клиент получит `Content-Type: image/png`.
- Метод `send` добавляет кодировку к текстовым типам. Для типа `text/plain` клиент получит `Content-Type: text/plain;charset=UTF-8`.
- Тип не влияет на то, скачает браузер файл или покажет. Браузер всегда скачивает файл с диска.

## Примеры

**Пример.** Код задает тип для файла CSV:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Engine\Response\File;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$response = new File(Application::getDocumentRoot() . '/upload/export/units.csv');
$response->setContentType('text/csv');

echo $response->getContentType();
```

Код выведет `text/csv`.

## Смотрите также

- [File::getContentType](get-content-type.md)
- [File::setName](set-name.md)
