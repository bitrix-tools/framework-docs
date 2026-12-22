---
title: Задать ID файла File::setId
description: Метод Output\File::setId задает идентификатор файла прошлой сборки, который удаляется перед сохранением нового файла.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `File::setId` задает ID файла: по нему [getUri](get-uri.md) строит адрес, а сохранение удаляет прежний файл.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Output\File`:

```php
public function setId(?int $id): static
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| id\* | `int`<br>`null` | ID файла прошлой сборки. `null` — файла еще нет |

## Возвращаемое значение

Текущий объект. Это позволяет собрать вызовы цепочкой.

## Особенности

- Метод ничего не проверяет: файла с таким ID может и не быть. Тогда [getUri](get-uri.md) вернет пустую строку.
- Прежний файл удаляется при сохранении нового. ID новой сборки возвращает результат, его сохраняют у себя и передают сюда в следующий раз.
- Значение приводится к целому типом параметра: строка с числом принимается, строка без числа вызывает ошибку типа.

## Примеры

**Пример.** Код задает ID и проверяет, что метод вернул тот же объект:

```php
<?php
use Bitrix\Main\Web\WebPacker\Output\File;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = new File();
$same = $file->setId(42);

echo $same === $file ? 'Тот же объект' : 'Другой объект', PHP_EOL;
echo $file->getId(), PHP_EOL;
```

Код выведет:

```text
Тот же объект
42
```

## Смотрите также

- [Получить ID файла File::getId](get-id.md)
- [Получить адрес файла File::getUri](get-uri.md)
- [Задать файл для сборки FileController::configureFile](../../file-controller/configure-file.md)
