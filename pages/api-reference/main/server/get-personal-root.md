---
title: Получить каталог ядра Server::getPersonalRoot
description: Метод Server::getPersonalRoot возвращает путь к каталогу ядра от корня сайта из BX_PERSONAL_ROOT, по умолчанию — /bitrix.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Server::getPersonalRoot` возвращает путь к каталогу ядра от корня сайта — значение `BX_PERSONAL_ROOT` из данных сервера. Если значения нет, метод возвращает `/bitrix`.

Аналог в классическом API — константа `BX_PERSONAL_ROOT`.

Сигнатура метода в классе `Bitrix\Main\Server`:

```php
public function getPersonalRoot()
```

## Возвращаемое значение

Метод возвращает строку из `BX_PERSONAL_ROOT`. Если ключа нет или значение пустое, метод возвращает `/bitrix`. Метод не возвращает `null`.

Статический метод [Application::getPersonalRoot](../application/get-personal-root.md) берет значение из объекта сервера текущего контекста и запоминает его.

## Примеры

**Пример.** Код создает объект сервера со своим каталогом ядра и пустой объект, затем выводит каталог из обоих:

```php
<?php
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$server = new Server(['BX_PERSONAL_ROOT' => '/bitrix-example']);
$emptyServer = new Server([]);

echo $server->getPersonalRoot() . PHP_EOL;
echo $emptyServer->getPersonalRoot();
```

Код выведет:

```text
/bitrix-example
/bitrix
```

## Смотрите также

- [Application::getPersonalRoot](../application/get-personal-root.md)
- [Server::getDocumentRoot](get-document-root.md)
