---
title: Получить значение правила Rule::getValue
description: Метод Rule::getValue возвращает действующее значение правила политики безопасности.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Rule::getValue` возвращает действующее значение правила.

Сигнатура метода в классе `Bitrix\Main\Authentication\Policy\Rule`:

```php
public function getValue()
```

## Возвращаемое значение

Метод возвращает значение. Для большинства правил это число. Если значение задано в настройках группы, оно может быть строкой с числом, поэтому перед строгим сравнением приведите его к `int`. Для масок сети это строка вида `255.255.0.0`.

## Особенности

Для требований, которые включают или выключают, метод не приводит значение к `Y` или `N`. Он возвращает `false`, если требование выключено, и значение из настроек группы, например `Y`, если включено. В политике из [createByPreset](../rules-collection/create-by-preset.md) включенное требование возвращает `true`. Чтобы получить `Y` или `N`, вызовите метод `getValues` класса [RulesCollection](../rules-collection/index.md).

## Примеры

**Пример.** Код читает минимальную длину пароля из политики по умолчанию:

```php
<?php
use Bitrix\Main\Authentication\Policy\RulesCollection;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$policy = RulesCollection::createByPreset();

echo $policy['PASSWORD_LENGTH']->getValue();
```

Код выведет `6`.

## Смотрите также

- [Rule::getTitle](get-title.md)
- [Rule::compare](compare.md)
- [RulesCollection](../rules-collection/index.md)
