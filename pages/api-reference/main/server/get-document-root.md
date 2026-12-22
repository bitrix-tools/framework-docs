---
title: Получить корневой каталог сайта Server::getDocumentRoot
description: Метод Server::getDocumentRoot возвращает абсолютный путь к корневому каталогу сайта из DOCUMENT_ROOT без косой черты в конце.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Server::getDocumentRoot` возвращает абсолютный путь к корневому каталогу сайта — значение `DOCUMENT_ROOT` из данных сервера.

Аналог в классическом API — элемент массива `$_SERVER['DOCUMENT_ROOT']`.

Сигнатура метода в классе `Bitrix\Main\Server`:

```php
public function getDocumentRoot()
```

## Возвращаемое значение

Метод возвращает строку пути без косой черты в конце. Конструктор [Server](index.md#implemented-methods) убирает из `DOCUMENT_ROOT` прямые и обратные косые черты в конце строки. Если ключа нет, метод возвращает `null`.

Статический метод [Application::getDocumentRoot](../application/get-document-root.md) берет значение из объекта сервера текущего контекста и запоминает его. Вызывайте этот метод, если в коде нет объекта сервера.

## Примеры

**Пример.** Код создает объект сервера с путем, который заканчивается косой чертой, и выводит корневой каталог:

```php
<?php
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$server = new Server(['DOCUMENT_ROOT' => '/var/www/example/']);

echo $server->getDocumentRoot();
```

Код выведет `/var/www/example`.

Конструктор убрал косую черту в конце пути.

## Смотрите также

- [Application::getDocumentRoot](../application/get-document-root.md)
- [Server::getPersonalRoot](get-personal-root.md)
- [Context::getServer](../context/get-server.md)
