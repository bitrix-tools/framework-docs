---
title: Назначить обработчик события Uploader::setHandler
description: Метод Uploader::setHandler назначает обработчик события загрузки, например onFileIsUploaded, и возвращает объект приемника.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Uploader::setHandler` назначает обработчик события загрузки. Вызывайте его до [checkPost](check-post.md).

Сигнатура метода в классе `Bitrix\Main\UI\Uploader\Uploader`:

```php
public function setHandler($name, $callback)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Имя события, например `onFileIsUploaded`. Все события и их аргументы перечислены в статье [Загрузка файлов Uploader](../../../../../ui/uploader.md) |
| callback\* | `callable` | Функция или метод, которые вызовет приемник |

## Возвращаемое значение

Метод возвращает текущий объект `Uploader`, поэтому вызовы можно объединить в цепочку.

## Особенности

- Обработчики событий файла `onFileIsStarted`, `onFileIsContinued` и `onFileIsUploaded` должны вернуть `true`. Если обработчик вернул `false` или ничего не вернул, приемник отмечает файл ошибкой.
- Обработчики событий загрузки и пакета прерывают загрузку, только если вернули `false`.
- Обработчик действует для всех объектов `Uploader` в текущем запросе, а не только для того, у которого вызван метод.

## Примеры

**Пример.** Код назначает обработчик, который отмечает файл проверенным и подтверждает прием, а затем проверяет, что метод вернул тот же объект. Обработчик не сохраняет файл, пример с сохранением — на странице [checkPost](check-post.md):

```php
<?php
use Bitrix\Main\UI\Uploader\Uploader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$uploader = new Uploader(['controlId' => 'documentScan']);

$result = $uploader->setHandler(
    'onFileIsUploaded',
    function ($hash, &$file, &$log, &$cidLog, &$error)
    {
        $file['checked'] = true;

        return true;
    }
);

var_dump($result === $uploader);
```

Код выведет `bool(true)`.

## Смотрите также

- [Uploader::__construct](construct.md)
- [Uploader::checkPost](check-post.md)
- [Загрузка файлов Uploader](../../../../../ui/uploader.md)
