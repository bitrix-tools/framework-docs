---
title: Получить группу, которая задала значение Rule::getGroupId
description: Метод Rule::getGroupId возвращает идентификатор группы пользователей, из настроек которой взято значение правила.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Rule::getGroupId` возвращает идентификатор группы пользователей, из настроек которой взято значение. По нему можно узнать, какая группа ужесточила правило.

Сигнатура метода в классе `Bitrix\Main\Authentication\Policy\Rule`:

```php
public function getGroupId(): int
```

## Возвращаемое значение

Метод возвращает идентификатор группы. Значение `0` означает, что правило не задала ни одна группа: действует значение по умолчанию или уровень из [createByPreset](../rules-collection/create-by-preset.md).

## Примеры

**Пример.** Код проверяет, какая группа задала длину пароля для пользователя с идентификатором `1`:

```php
<?php
require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$rule = CUser::getPolicy(1)['PASSWORD_LENGTH'];

if ($rule->getGroupId() > 0)
{
    echo 'значение задала группа ' . $rule->getGroupId();
}
else
{
    echo 'действует значение по умолчанию';
}
```

Результат зависит от настроек групп пользователя.

## Смотрите также

- [Rule::getValue](get-value.md)
- [Задать политику безопасности группы](../../../../../cms-basics/user-groups.md#security-policy)
