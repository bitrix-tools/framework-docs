---
title: Получить параметры вызова Profile::getCallParameter
description: Метод Profile::getCallParameter возвращает параметры, с которыми сборка вызывает метод в конце модуля.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Profile::getCallParameter` возвращает параметры вызова, который сборка дописывает в конец модуля.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Resource\Profile`:

```php
public function getCallParameter()
```

## Возвращаемое значение

Массив параметров. У нового профиля массив пустой.

## Особенности

- Пустой массив сборка передает в вызов как `{}`: `window.demoInit({});`.
- Непустой массив уходит в JS объектом: `window.demoInit({"color":"red"});`.
- Метод возвращает массив в том виде, в каком его записал [setCallParameter](set-call-parameter.md): вложенность сохраняется.
- Параметры попадают в JS только вместе с методом вызова. Без метода они ни на что не влияют.

## Примеры

**Пример.** Код выводит параметры у нового профиля и у профиля из конструктора:

```php
<?php
use Bitrix\Main\Web\WebPacker\Resource\Profile;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo json_encode((new Profile())->getCallParameter()) . PHP_EOL;
echo json_encode((new Profile('window.demoInit', ['color' => 'red']))->getCallParameter()) . PHP_EOL;
```

Код выведет:

```text
[]
{"color":"red"}
```

## Смотрите также

- [Profile::setCallParameter](set-call-parameter.md)
- [Profile::getCallMethod](get-call-method.md)
