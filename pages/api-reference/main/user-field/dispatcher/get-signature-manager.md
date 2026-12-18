---
title: Получить менеджер подписей Dispatcher::getSignatureManager
description: Метод Dispatcher::getSignatureManager возвращает менеджер подписей и создает его при первом обращении.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Dispatcher::getSignatureManager` возвращает менеджер подписей. Если менеджер еще не задан, метод создает объект `SignatureManager`.

Через менеджер ядро подписывает данные, которые передает интерфейс. Скрипт `main/tools/uf.php` проверяет им подпись шаблона сайта, скрипт `main/jscore.php` подписывает идентификатор шаблона.

Сигнатура метода в классе `Bitrix\Main\UserField\Dispatcher`:

```php
public function getSignatureManager()
```

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\UserField\SignatureManager`. Объект один на диспетчер.

## Особенности

- Менеджер подписывает данные объектом `Signer` с солью из функции `bitrix_sessid()`. Поэтому подпись действует в пределах сессии.
- Менеджер можно заменить методом [setSignatureManager](set-signature-manager.md). Метод вернет заданный объект, а не созданный по умолчанию.

## Примеры

**Пример.** Код получает менеджер, подписывает строку и проверяет подпись:

```php
<?php
use Bitrix\Main\UserField\Dispatcher;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$dispatcher = new Dispatcher();
$manager = $dispatcher->getSignatureManager();

$signature = $manager->getSignature('units');

var_dump($dispatcher->getSignatureManager() === $manager);
var_dump($manager->validateSignature('units', $signature));
```

Код выведет:

```text
bool(true)
bool(true)
```

## Смотрите также

- [setSignatureManager](set-signature-manager.md)
- [getSignature](get-signature.md)
