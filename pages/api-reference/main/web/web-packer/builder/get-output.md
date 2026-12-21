---
title: Получить вывод сборки Builder::getOutput
description: Метод Builder::getOutput возвращает заданный вывод, а без него создает вывод по умолчанию Output\Base.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Builder::getOutput` возвращает вывод сборки. Если вывод не задавали, метод создает вывод по умолчанию.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Builder`:

```php
public function getOutput()
```

## Возвращаемое значение

Объект `Bitrix\Main\Web\WebPacker\Output\Base` или его наследник:

| Значение | Когда |
| --- | --- |
| Заданный вывод | Вывод назначили методом [setOutput](set-output.md) |
| Новый `Output\Base` | Вывод не задавали. Метод создает объект и запоминает его в сборщике |

## Особенности

- Созданный по умолчанию вывод остается в объекте: следующий вызов вернет тот же объект, а не новый.
- Метод не собирает пакет, поэтому его можно вызывать до [build](build.md).
- Метод вызывается из [build](build.md): сборка берет вывод только через него.

## Примеры

**Пример.** Код выводит класс вывода по умолчанию и проверяет, что заданный вывод возвращается тем же объектом:

```php
<?php
use Bitrix\Main\Web\WebPacker\Builder;
use Bitrix\Main\Web\WebPacker\Output\Base;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$builder = new Builder();
echo get_class($builder->getOutput()) . PHP_EOL;
var_dump($builder->getOutput() === $builder->getOutput());

$custom = new Base();
var_dump($builder->setOutput($custom)->getOutput() === $custom);
```

Код выведет:

```text
Bitrix\Main\Web\WebPacker\Output\Base
bool(true)
bool(true)
```

## Смотрите также

- [Builder::setOutput](set-output.md)
- [Builder::build](build.md)
