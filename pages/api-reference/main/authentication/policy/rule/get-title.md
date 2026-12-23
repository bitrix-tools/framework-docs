---
title: Получить название правила Rule::getTitle
description: Метод Rule::getTitle возвращает название правила политики безопасности на текущем языке.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Rule::getTitle` возвращает название правила для вывода пользователю.

Сигнатура метода в классе `Bitrix\Main\Authentication\Policy\Rule`:

```php
public function getTitle()
```

## Возвращаемое значение

Метод возвращает название, `string`. Текст зависит от текущего языка.

## Примеры

**Пример.** Код выводит коды и названия всех правил политики пользователя с идентификатором `1`:

```php
<?php
require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (CUser::getPolicy(1) as $code => $rule)
{
    echo $code . ': ' . $rule->getTitle() . PHP_EOL;
}
```

Код выведет код и название каждого правила, например строку с кодом `PASSWORD_LENGTH`.

## Смотрите также

- [Rule::getValue](get-value.md)
- [RulesCollection](../rules-collection/index.md)
