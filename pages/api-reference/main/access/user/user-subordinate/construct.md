---
title: Создать объект проверки связи UserSubordinate::__construct
description: Конструктор UserSubordinate сохраняет идентификатор пользователя, для которого проверяют связь с другими пользователями.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `UserSubordinate::__construct` создает объект и сохраняет идентификатор пользователя. Связь с другими пользователями проверяют методом [getSubordinate](get-subordinate.md).

Сигнатура метода в классе `Bitrix\Main\Access\User\UserSubordinate`:

```php
public function __construct(int $userId)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userId\* | `int` | Задает идентификатор пользователя, для которого проверяют связь |

## Особенности

- Конструктор только сохраняет идентификатор. Отделы, структуру компании и существование пользователя он не проверяет.

## Примеры

**Пример.** Код создает два объекта и проверяет связь каждого пользователя с самим собой и с другим пользователем:

```php
<?php
use Bitrix\Main\Access\User\UserSubordinate;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$first = new UserSubordinate(1);
$second = new UserSubordinate(2);

echo $first->getSubordinate(1) . PHP_EOL;
echo $second->getSubordinate(2) . PHP_EOL;
echo $first->getSubordinate(2) . PHP_EOL;
```

Например: первые два объекта возвращают значение для самого пользователя, а пользователь `2` служебный и ни в один отдел не входит.

```text
1
1
0
```

## Смотрите также

- [UserSubordinate::getSubordinate](get-subordinate.md)
- [UserModel::getSubordinate](../user-model/get-subordinate.md)
