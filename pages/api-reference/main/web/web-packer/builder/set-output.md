---
title: Задать вывод сборки Builder::setOutput
description: Метод Builder::setOutput назначает объект вывода, который соберет пакет при вызове build, и возвращает текущий сборщик.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Builder::setOutput` задает вывод сборки. Вывод решает, что сборщик отдаст: строку с содержимым или файл с загрузчиком.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Builder`:

```php
public function setOutput(Output\Base $output)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| output\* | `Bitrix\Main\Web\WebPacker\Output\Base` | Объект вывода. Готовые выводы: `Output\Base` и [Output\File](../output/file/index.md) у [FileController](../file-controller/index.md) |

## Возвращаемое значение

Текущий объект `Builder` — для цепочки вызовов.

## Особенности

- Тип параметра объявлен классом `Output\Base`, поэтому принимается любой его наследник.
- [FileController](../file-controller/index.md) переопределяет метод и принимает только `Output\File`: на другой объект он бросает `\Bitrix\Main\ArgumentException`.
- Заданный вывод хранится в объекте до следующей замены: [getOutput](get-output.md) возвращает его же.

## Примеры

**Пример.** Код задает вывод и проверяет, что сборщик вернул себя, а вывод сохранился:

```php
<?php
use Bitrix\Main\Web\WebPacker\Builder;
use Bitrix\Main\Web\WebPacker\Output\Base;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$builder = new Builder();
$output = new Base();

var_dump($builder->setOutput($output) === $builder);
var_dump($builder->getOutput() === $output);
```

Код выведет:

```text
bool(true)
bool(true)
```

## Смотрите также

- [Builder::getOutput](get-output.md)
- [Builder::build](build.md)
