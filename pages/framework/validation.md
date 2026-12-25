---
title: Валидация
description: 'Валидация данных в Bitrix Framework: правила для объектов, вложенных значений, массивов и параметров контроллера.'
---

Валидация данных — это проверка информации на соответствие заданным правилам. Например, числовой идентификатор должен быть положительным, а email — соответствовать формату адреса.

Система валидации доступна с версии `24.300.0` главного модуля.

## Как использовать валидацию

В Bitrix Framework данные можно проверять вручную в конструкторе или методах. Ручные проверки приводят к дублированию кода и усложняют его поддержку.

```php
public function __construct(int $userId)
{
    if ($userId <= 0)
    {
        throw new \Exception();
    }
    $this->userId = $userId;
}
```

Чтобы сократить код, используйте систему валидации на основе атрибутов. Она позволяет:

-  задавать правила в классах,

-  проверять объекты через единый сервис,

-  проверять параметры действий контроллера до вызова действия,

-  централизованно обрабатывать ошибки.

{% note info "" %}

Система валидации `Bitrix\Main\Validation` не проверяет данные, которые передают в методы `add()` и `update()` ORM-класса. У полей ORM свой механизм валидаторов — читайте о нем в статье [Концепция ORM](./../orm/orm-concepts.md#validators). Валидатор из `Bitrix\Main\Validation` можно вызвать внутри callable-валидатора поля ORM, пример есть в той же статье.

{% endnote %}

Правило и валидатор выполняют разные задачи. Правило — PHP-атрибут, который связывает свойство, параметр или класс с проверкой. Валидатор реализует интерфейс `ValidatorInterface`, проверяет переданное значение и возвращает `ValidationResult`.

### Как добавить правила в класс

1. Создайте класс. Например, `User` со свойствами `id`, `email` и `phone`.

   ```php
   final class User
   {
       private ?int $id;
       private ?string $email;
       private ?string $phone;

       // getters & setters ...
   }
   ```

2. Добавьте атрибуты валидации свойствам: `#[PositiveNumber]`, `#[Email]` и `#[Phone]`. Добавьте классу атрибут `#[AtLeastOnePropertyNotEmpty(['email', 'phone'])]`, тогда хотя бы одно из свойств `email` и `phone` должно быть заполнено. Готовые атрибуты перечислены в разделе [Доступные атрибуты и валидаторы](#available-rules).

   ```php
   use Bitrix\Main\Validation\Rule\AtLeastOnePropertyNotEmpty;
   use Bitrix\Main\Validation\Rule\Email;
   use Bitrix\Main\Validation\Rule\Phone;
   use Bitrix\Main\Validation\Rule\PositiveNumber;

   #[AtLeastOnePropertyNotEmpty(['email', 'phone'])]
   final class User
   {
       #[PositiveNumber]
       private ?int $id;

       #[Email]
       private ?string $email;

       #[Phone]
       private ?string $phone;

       public function setEmail(string $email): void
       {
           $this->email = $email;
       }

       public function setPhone(string $phone): void
       {
           $this->phone = $phone;
       }

       // getters ...
   }
   ```

3. Проверьте валидацию. Сервис [`ValidationService`](../api-reference/main/validation/validation-service/index.md) зарегистрирован в [сервис-локаторе](./service-locator.md) по ключу `main.validation.service`. Получите его строкой `ServiceLocator::getInstance()->get('main.validation.service')`.

   Метод [`validate()`](../api-reference/main/validation/validation-service/validate.md) сервиса проверяет объект и возвращает `ValidationResult`. Класс `ValidationResult` наследует `Bitrix\Main\Result`, работа с ним описана в статье [Результат работы и ошибки](./results-and-errors.md).

   Результат содержит ошибки всех свойств, которые не прошли проверку. Если у одного свойства ошибку нашли несколько атрибутов, ошибка следующего атрибута заменяет ошибку предыдущего. Например, для пустой строки с атрибутами `#[NotEmpty]` и `#[Length(min: 3)]` в результате останется только ошибка `Length`. Если предыдущий атрибут нашел больше ошибок, чем следующий, лишние ошибки остаются в результате. Например, `#[Range]` для нечислового значения находит две ошибки. После исправления значения проверьте объект снова.

   ```php
   use Bitrix\Main\DI\ServiceLocator;
   use Bitrix\Main\Result;
   use Bitrix\Main\Validation\ValidationService;

   class UserService
   {
       private ValidationService $validation;

       public function __construct()
       {
           $this->validation = ServiceLocator::getInstance()->get('main.validation.service');
       }

       public function create(?string $email, ?string $phone): Result
       {
           $user = new User();
           if ($email !== null)
           {
               $user->setEmail($email);
           }
           if ($phone !== null)
           {
               $user->setPhone($phone);
           }

           $result = $this->validation->validate($user);
           if (!$result->isSuccess())
           {
               return $result;
           }

           // save logic ...
           return $result;
       }
   }
   ```

Валидация работает через рефлексию, поэтому проверяет свойства класса с любым модификатором доступа: `public`, `protected` и `private`.

Если класс объекта наследует другой класс, сервис проверяет не все правила родителя:

-  унаследованные свойства `public` и `protected` — проверяет,

-  свойства `private` родительского класса — не проверяет,

-  атрибуты, которые указаны у родительского класса, — не проверяет. Повторите их у класса-наследника,

-  свойство, которое наследник объявил заново, — проверяет только по атрибутам наследника.

{% note warning "" %}

-  Если свойство с типом `nullable` не инициализировано, валидация пропускает его.

-  Если не инициализировано свойство с типом, который не допускает `null`, сервис возвращает ошибку «Не установлено значение обязательного поля». Код ошибки — имя свойства.

-  Свойство без типа, которое не инициализировано, валидация пропускает.

-  Если свойству присвоено значение `null`, оно считается инициализированным. Сервис передает `null` валидаторам этого свойства.

{% endnote %}

### Необязательные свойства {#optional-properties}

Готовые атрибуты свойств, кроме `Validatable`, проверяют и значение `null`. Для `null` они возвращают ошибку, например `Email` — «Значение поля не является адресом электронной почты». Исключение — `InArray`: он пропускает `null`, если значение есть в списке `validValues` или равно элементу списка при нестрогом сравнении.

Чтобы свойство было необязательным, объявите его с типом `nullable` без значения по умолчанию и не присваивайте ему `null`. Валидация пропустит неинициализированное свойство.

```php
use Bitrix\Main\Validation\Rule\Email;

final class ContactDto
{
    #[Email]
    public ?string $email;

    public function __construct(?string $email = null)
    {
        // null не присваиваем: свойство останется неинициализированным, и валидация его пропустит
        if ($email !== null)
        {
            $this->email = $email;
        }
    }

    public function getEmail(): ?string
    {
        return $this->email ?? null;
    }
}
```

Не объявляйте такое свойство в конструкторе, например `public ?string $email = null` в списке параметров. PHP присвоит ему `null`, и проверка завершится ошибкой.

### Вложенные объекты

Используйте атрибут `#[Validatable]` для вложенных объектов. Сервис проверяет вложенный объект по его атрибутам и добавляет к коду ошибки имя свойства через точку, например `order.payment.status`.

Атрибут `#[Validatable]` обрабатывает значения так:

-  `null` — проверку пропускает,

-  объект — проверяет по атрибутам его класса,

-  другое значение, например массив или строка, — выбрасывает исключение `Bitrix\Main\ArgumentException`.

```php
use Bitrix\Main\DI\ServiceLocator;
use Bitrix\Main\Validation\Rule\NotEmpty;
use Bitrix\Main\Validation\Rule\PositiveNumber;
use Bitrix\Main\Validation\Rule\Recursive\Validatable;

class Buyer
{
    #[PositiveNumber]
    public ?int $id;
    #[Validatable]
    public ?Order $order;
}

class Order
{
    #[PositiveNumber]
    public int $id;
    #[Validatable]
    public ?Payment $payment;
}

class Payment
{
    #[NotEmpty]
    public string $status;
    #[NotEmpty(errorMessage: 'Custom message error')]
    public string $systemCode;
}

// validation
$validationService = ServiceLocator::getInstance()->get('main.validation.service');
$buyer = new Buyer();
$buyer->id = 0;
$result1 = $validationService->validate($buyer);
// "id: Значение поля должно быть не меньше, чем 1"
foreach ($result1->getErrors() as $error)
{
    echo $error->getCode() . ': ' . $error->getMessage() . PHP_EOL;
}
echo PHP_EOL;

$buyer->id = 1;
$order = new Order();
$order->id = -1;
$buyer->order = $order;
$result2 = $validationService->validate($buyer);
// "order.id: Значение поля должно быть не меньше, чем 1"
foreach ($result2->getErrors() as $error)
{
    echo $error->getCode() . ': ' . $error->getMessage() . PHP_EOL;
}
echo PHP_EOL;

$buyer->order->id = 123;
$payment = new Payment();
$payment->status = '';
$payment->systemCode = '';
$buyer->order->payment = $payment;
$result3 = $validationService->validate($buyer);
// "order.payment.status: Значение поля не может быть пустым"
// "order.payment.systemCode: Custom message error"
foreach ($result3->getErrors() as $error)
{
    echo $error->getCode() . ': ' . $error->getMessage() . PHP_EOL;
}
```

### Валидация массивов

Атрибут `#[ElementsType]` проверяет, что все элементы массива соответствуют одному из типов перечисления `\Bitrix\Main\Validation\Rule\Enum\Type`.

-  `Type::Integer` — целое число.

-  `Type::String` — строка.

-  `Type::Float` — число с плавающей точкой.

-  `Type::Numeric` — число или строка с числом, для которой `is_numeric()` возвращает `true`.

```php
use Bitrix\Main\DI\ServiceLocator;
use Bitrix\Main\Validation\Rule\ElementsType;
use Bitrix\Main\Validation\Rule\Enum\Type;
use Bitrix\Main\Validation\Rule\NotEmpty;

final class UserSettingsDto
{
    public function __construct(
        // Свойство должно быть непустым массивом
        #[NotEmpty]
        // Все элементы массива должны быть целыми числами
        #[ElementsType(Type::Integer)] // Используем элемент перечисления
        public array $favoriteIds = []
    )
    {}
}

// Пример использования
$validationService = ServiceLocator::getInstance()->get('main.validation.service');

$settings = new UserSettingsDto([1, 2, 3]);
$result = $validationService->validate($settings); // Успешно

$invalidSettings = new UserSettingsDto([1, 'текст', 3]);
$result = $validationService->validate($invalidSettings); // Ошибка
// Код ошибки: favoriteIds, сообщение: «Неправильный тип аргумента»
```

{% note info "" %}

Атрибут `#[ElementsType]` не проверяет, заполнен ли массив. Для этого требуется дополнительно использовать атрибут `#[NotEmpty]`.

{% endnote %}

Атрибут `#[ElementsType]` останавливает проверку на первом неподходящем элементе и возвращает одну ошибку. В атрибут передайте один из двух параметров: `typeEnum` с элементом перечисления `Type` или `className` с именем класса. Если не передать ни один, атрибут выбросит исключение `Bitrix\Main\ArgumentException`.

Если элементы требуют нескольких правил, создайте для элемента отдельный объект передачи данных (DTO). Атрибут `#[ElementsType]` проверит класс каждого элемента, а `#[Validatable(iterable: true)]` запустит валидацию вложенных объектов. С параметром `iterable: true` значение свойства должно быть массивом или другим набором, который можно обойти в цикле, а каждый элемент — объектом. Иначе сервис выбросит исключение `Bitrix\Main\ArgumentException`. Если значение свойства — `null`, сервис пропустит проверку. Код ошибки элемента содержит его индекс, например `tags.2.name`.

```php
use Bitrix\Main\DI\ServiceLocator;
use Bitrix\Main\Validation\Rule\ElementsType;
use Bitrix\Main\Validation\Rule\Length;
use Bitrix\Main\Validation\Rule\Recursive\Validatable;
use Bitrix\Main\Validation\Rule\RegExp;

// DTO для одного элемента (тега)
final class TagDto
{
    public function __construct(
        #[RegExp('/^[a-z0-9\-_]+$/')]
        #[Length(max: 20)]
        public string $name
    )
    {}
}

final class ArticleDto
{
    public function __construct(
        #[ElementsType(className: TagDto::class)]
        #[Validatable(iterable: true)]
        public array $tags = []
    )
    {}
}

// Использование
$article = new ArticleDto();
$article->tags = [
    new TagDto('tag1'),
    new TagDto('tag2'),
    new TagDto('Invalid Tag!'), // Вызовет ошибку: не соответствует RegExp
];

$validationService = ServiceLocator::getInstance()->get('main.validation.service');
$result = $validationService->validate($article);
if (!$result->isSuccess())
{
    foreach ($result->getErrors() as $error)
    {
        // Путь к ошибке будет включать индекс элемента, например: "tags.2.name"
        echo $error->getCode() . ': ' . $error->getMessage() . PHP_EOL;
    }
}
```

Массив с разнородными параметрами не задает тип каждого значения. Измените структуру объекта одним из способов:

-  **Преобразуйте массив в свойства объекта.** Если массив содержит пары `ключ => значение`, создайте для каждого параметра отдельное типизированное свойство класса с конкретными атрибутами валидации.

-  **Вынесите массив в отдельный объект.** Создайте класс для данных из массива и добавьте его как типизированное свойство в исходный DTO.

### Валидация в контроллерах {#validaciya-v-kontrollerah}

В [контроллерах](./controllers.md) система валидации проверяет данные из запроса до их обработки.

Для скалярного значения добавьте правило непосредственно к параметру действия. Механизм привязки аргументов проверяет значение до вызова действия.

Укажите у параметра тип, например `int`, `string` или `array`. Контроллер не проверяет по атрибутам:

-  параметр без типа,

-  параметр с типом-перечислением `enum`,

-  значение по умолчанию, если параметр не передан в запросе.

```php
use Bitrix\Main\Engine\Controller;
use Bitrix\Main\Validation\Rule\PositiveNumber;

class UserController extends Controller
{
    public function getAction(#[PositiveNumber] int $id): array
    {
        return ['id' => $id];
    }
}
```

Если значение не прошло проверку, контроллер не вызывает действие и возвращает ответ со статусом `error`. В ответе одна ошибка — первая из найденных, с сообщением вида `Invalid value to match parameter: [id] Значение поля должно быть не меньше, чем 1.` Формат ответа с ошибками описан в разделе [Обработать ошибки](./controllers.md#obrabotat-oshibki). [Группы валидации](#groups) для параметров действия не применяются.

Для набора связанных значений создайте DTO.

```php
use Bitrix\Main\Validation\Rule\NotEmpty;
use Bitrix\Main\Validation\Rule\PhoneOrEmail;

final class CreateUserDto
{
    public function __construct(
        #[PhoneOrEmail]
        public ?string $login = null,

        #[NotEmpty]
        public ?string $password = null,

        #[NotEmpty]
        public ?string $passwordRepeat = null,
    )
    {}
}
```

Атрибуты проверяют каждое поле отдельно и не сравнивают `password` с `passwordRepeat`. Сравните их в действии или создайте [атрибут класса](#class-attributes).

Проверьте DTO в действии контроллера.

```php
use Bitrix\Main\DI\ServiceLocator;
use Bitrix\Main\Engine\Controller;
use Bitrix\Main\Validation\ValidationService;

class UserController extends Controller
{
    private ValidationService $validation;

    protected function init()
    {
        parent::init();

        $this->validation = ServiceLocator::getInstance()->get('main.validation.service');
    }

    public function createAction(): ?array
    {
        $dto = new CreateUserDto();
        $dto->login = (string)$this->getRequest()->get('login');
        $dto->password = (string)$this->getRequest()->get('password');
        $dto->passwordRepeat = (string)$this->getRequest()->get('passwordRepeat');

        $result = $this->validation->validate($dto);
        if (!$result->isSuccess())
        {
            $this->addErrors($result->getErrors());

            return null;
        }

        // create logic ...
        return [];
    }
}
```

Создайте фабричный метод в DTO, чтобы избежать повторения кода.

```php
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Validation\Rule\NotEmpty;
use Bitrix\Main\Validation\Rule\PhoneOrEmail;

final class CreateUserDto
{
    public function __construct(
        #[PhoneOrEmail]
        public ?string $login = null,

        #[NotEmpty]
        public ?string $password = null,

        #[NotEmpty]
        public ?string $passwordRepeat = null,
    )
    {}

    public static function createFromRequest(HttpRequest $request): self
    {
        return new static(
            login: (string)$request->get('login'),
            password: (string)$request->get('password'),
            passwordRepeat: (string)$request->get('passwordRepeat'),
        );
    }
}
```

Класс `Bitrix\Main\Validation\Engine\AutoWire\ValidationParameter` создает DTO через указанную фабрику и проверяет его перед передачей в действие. Фабрику регистрирует метод `getAutoWiredParameters()` контроллера — механизм описан в разделе [Автоваринг](./controllers.md#autowiring).

```php
use Bitrix\Main\Engine\Controller;
use Bitrix\Main\Validation\Engine\AutoWire\ValidationParameter;

class UserController extends Controller
{
    public function getAutoWiredParameters()
    {
        return [
            new ValidationParameter(
                CreateUserDto::class,
                fn() => CreateUserDto::createFromRequest($this->getRequest()),
            ),
        ];
    }

    public function createAction(CreateUserDto $dto): array
    {
        // create logic ...
        return [];
    }
}
```

При ошибке валидации контроллер не вызывает метод `createAction` и возвращает ошибки проверки DTO.

**Пример.** Ответ, если поле `password` пустое, а остальные поля заполнены:

```json
{
    "data": null,
    "errors": [
        {
            "code": "password",
            "customData": null,
            "message": "Значение поля не может быть пустым"
        }
    ],
    "status": "error"
}
```

### Валидаторы без атрибутов

Применяйте валидаторы без атрибутов для разовой проверки данных, когда нет необходимости описывать правила в объекте. Такой вариант подходит для существующего кода с массивами и нетипизированными переменными.

```php
use Bitrix\Main\Validation\Validator\EmailValidator;
$email = 'bitrix@bitrix.ru';
$validator = new EmailValidator();
$result = $validator->validate($email);
if (!$result->isSuccess())
{
    // ...
}
```

### Сообщение об ошибке после валидации

В параметре `errorMessage` можно указать текст, который валидатор вернет при ошибке.

```php
use Bitrix\Main\DI\ServiceLocator;
use Bitrix\Main\Validation\Rule\PositiveNumber;

class User
{
    public function __construct(
        #[PositiveNumber(errorMessage: 'Invalid ID!')]
        public readonly int $id
    )
    {}
}
$user = new User(-150);
$service = ServiceLocator::getInstance()->get('main.validation.service');
$result = $service->validate($user);
foreach ($result->getErrors() as $error)
{
    echo $error->getMessage();
}
// output: 'Invalid ID!'
```

Если сообщение должно зависеть от языка, передайте в параметр `errorMessage` объект `LocalizableMessage`. Параметр `phraseSrcFile` задает PHP-файл, которому принадлежит фраза. Создайте для него языковой файл в каталоге `lang/<код языка>` с сохранением относительного пути и определите в нем элемент массива `$MESS` с указанным кодом. Где размещать языковые файлы, описано в статье [Локализация](../advanced/localization.md).

```php
use Bitrix\Main\Localization\LocalizableMessage;
use Bitrix\Main\Validation\Rule\PositiveNumber;

class User
{
    public function __construct(
        #[PositiveNumber(errorMessage: new LocalizableMessage(
            'MY_MODULE_INVALID_ID',
            phraseSrcFile: __FILE__
        ))]
        public readonly int $id
    )
    {}
}
```

**Пример.** Без параметра `errorMessage` валидатор возвращает стандартное сообщение:

```php
use Bitrix\Main\DI\ServiceLocator;
use Bitrix\Main\Validation\Rule\PositiveNumber;

class User
{
    public function __construct(
        #[PositiveNumber]
        public readonly int $id
    )
    {}
}
$user = new User(-150);
$service = ServiceLocator::getInstance()->get('main.validation.service');
$result = $service->validate($user);
foreach ($result->getErrors() as $error)
{
    echo $error->getMessage();
}
// output: 'Значение поля должно быть не меньше, чем 1'
```

### Получить сработавший валидатор

Результат валидации хранит ошибки [`\Bitrix\Main\Validation\ValidationError`](../api-reference/main/validation/validation-error/index.md). Класс наследует `Bitrix\Main\Error` и добавляет валидатор, который не пропустил значение.

```php
new ValidationError($message, $code = 0, $customData = null, ?ValidatorInterface $failedValidator = null)
```

-  `$message` — текст ошибки: строка или объект `LocalizableMessage`.

-  `$code` — код ошибки. Для ошибок атрибутов свойств сервис записывает в код путь к свойству. Это имя свойства, а для вложенных объектов и элементов массива — путь через точку, например `order.payment.status` или `tags.2.name`. Если валидатор сам задал код, сервис добавляет путь перед ним, например `email.MY_CODE`. Ошибки атрибутов корневого класса путь не получают. Их код задает атрибут, у готовых атрибутов класса код равен `0`. Ошибки атрибутов класса вложенного объекта получают путь к свойству, например `order` или `tags.2`. Исключение — элемент массива с ключом `0`: код ошибки атрибута его класса будет `tags`, а не `tags.0`.

-  `$customData` — дополнительные данные ошибки.

-  `$failedValidator` — объект валидатора, который вернул ошибку. Метод `getFailedValidator()` возвращает его или `null`.

**Пример.** Код получает валидатор, который не пропустил значение.

```php
use Bitrix\Main\DI\ServiceLocator;

$service = ServiceLocator::getInstance()->get('main.validation.service');
// $dto — объект с атрибутами валидации
$errors = $service->validate($dto)->getErrors();
foreach ($errors as $error)
{
    $failedValidator = $error->getFailedValidator();
    // ...
}
```

### Доступные атрибуты и валидаторы {#available-rules}

Bitrix Framework предоставляет готовые атрибуты и валидаторы для самых частых сценариев проверки данных.

Атрибуты находятся в пространстве имен `Bitrix\Main\Validation\Rule`, атрибут `Validatable` — в `Bitrix\Main\Validation\Rule\Recursive`. Кроме параметров из таблиц, каждый атрибут, кроме `Validatable`, принимает два необязательных параметра:

-  `errorMessage` — текст ошибки вместо стандартного: строка или `LocalizableMessage`, по умолчанию `null`,

-  `groups` — массив [групп валидации](#groups), в которых действует атрибут, по умолчанию пустой массив — атрибут действует во всех группах.

Параметры передают по порядку или по имени, например `#[Length(max: 20)]`. Параметры без значения по умолчанию обязательны. У большинства атрибутов `errorMessage` и `groups` идут последними. Исключения — `InArray` и `AtLeastOnePropertyNotEmpty`: в них `errorMessage` стоит перед `showValues` и `showPropertyNames`. Поэтому `showValues` и `showPropertyNames` передавайте только по имени, например `#[InArray(['new', 'done'], showValues: true)]`.

*Обязательные параметры обозначены \*.*

**Атрибуты свойств и параметров действий:**

| Атрибут | Параметры | Что проверяет |
|---|---|---|
| `ElementsType` | `?Type typeEnum = null`, `?string className = null` | Все элементы массива имеют тип из перечисления `Type` или являются объектами класса `className`. Нужен один из двух параметров |
| `Email` | `bool strict = false`, `bool domainCheck = false` | Значение — адрес email. Без `strict` валидатор отбрасывает пробелы по краям и принимает адрес в скобках, например `Иван <ivan@example.com>`. С `strict` допустим только сам адрес. `domainCheck` проверяет, что у домена есть DNS-запись `MX` или `A` |
| `InArray` | `array validValues`\*, `bool strict = false`, `bool showValues = false` | Значение входит в массив `validValues`. `strict` включает строгое сравнение типов, `showValues` добавляет допустимые значения в текст ошибки |
| `Json` | — | Значение — корректная строка JSON |
| `Length` | `?int min = null`, `?int max = null` | Длина строки не меньше `min` и не больше `max`. Нужен хотя бы один из двух параметров, иначе валидатор выбросит исключение `Bitrix\Main\ArgumentException` |
| `Max` | `int max`\* | Значение не больше `max` |
| `Min` | `int min`\* | Значение не меньше `min` |
| `NotEmpty` | `bool allowZero = false`, `bool allowSpaces = false` | Значение не пустое. Пустые значения — `null`, `false`, `0`, `'0'`, пустая строка, строка из пробелов и пустой массив. `allowZero` разрешает `0` и `'0'`, `allowSpaces` — строку из пробелов |
| `Phone` | — | Значение — номер телефона |
| `PhoneOrEmail` | `bool strict = false`, `bool domainCheck = false` | Значение — номер телефона или адрес email. Параметры относятся к проверке email |
| `PositiveNumber` | — | Значение — число не меньше `1` |
| `Range` | `int min`\*, `int max`\* | Значение не меньше `min` и не больше `max` |
| `RegExp` | `string pattern`\*, `int flags = 0`, `int offset = 0` | Значение соответствует регулярному выражению. `flags` и `offset` передаются в `preg_match()` |
| `Url` | — | Значение — корректный URL |
| `Validatable` | `bool iterable = false` | Запускает проверку вложенного объекта, а с `iterable: true` — каждого объекта набора |

**Атрибуты классов:**

| Атрибут | Параметры | Что проверяет |
|---|---|---|
| `AtLeastOnePropertyNotEmpty` | `array propertyNames`\*, `bool allowZero = false`, `bool allowEmptyString = false`, `bool showPropertyNames = false` | Хотя бы одно свойство из `propertyNames` не пустое. `allowZero` считает заполненным число `0`, `allowEmptyString` — пустую строку. `showPropertyNames` добавляет имена свойств в текст ошибки |
| `OnlyOneOfPropertyRequired` | `array propertyNames`\* | Ровно одно свойство из `propertyNames` не пустое. Пустые значения — `null`, `false`, `0`, `'0'`, пустая строка и пустой массив |

**Валидаторы** находятся в пространстве имен `Bitrix\Main\Validation\Validator`. Параметры конструкторов приведены в таблице. У валидатора нет параметров `errorMessage` и `groups`.

| Валидатор | Параметры конструктора | Что проверяет |
|---|---|---|
| `AtLeastOneNotEmptyValidator` | `bool allowZero = false`, `bool allowEmptyString = false`, `array propertyNames = []`, `bool showPropertyNames = false` | Хотя бы один элемент массива не пустой. `propertyNames` не влияет на проверку: эти имена попадают в текст ошибки, если `showPropertyNames` равен `true` |
| `EmailValidator` | `bool strict = false`, `bool domainCheck = false` | Значение — адрес email |
| `InArrayValidator` | `array validValues`\*, `bool strict = false`, `bool showValues = false` | Значение входит в массив допустимых значений |
| `JsonValidator` | — | Значение — корректная строка JSON |
| `LengthValidator` | `?int min = null`, `?int max = null` | Длина строки в заданных границах |
| `MaxValidator` | `int max`\* | Значение не больше `max` |
| `MinValidator` | `int min`\* | Значение не меньше `min` |
| `NotEmptyValidator` | `bool allowZero = false`, `bool allowSpaces = false` | Значение не пустое |
| `PhoneValidator` | — | Значение — номер телефона |
| `RegExpValidator` | `string pattern`\*, `int flags = 0`, `int offset = 0` | Значение соответствует регулярному выражению |
| `UrlValidator` | — | Значение — корректный URL |

### Группы валидации {#groups}

Группы включают разные наборы правил для одного объекта, например при создании и при изменении записи. Атрибут с параметром `groups` действует только в перечисленных группах. Атрибут без параметра `groups` действует всегда.

Группу передают вторым аргументом метода `validate()`: строкой, элементом перечисления `enum` или объектом `Stringable`. Если группу не передать, сервис проверяет все атрибуты. Подробнее о сравнении групп — в описании метода [`ValidationService::validate()`](../api-reference/main/validation/validation-service/validate.md).

**Пример.** Поле `id` проверяется только в группе `update`, поле `title` — всегда.

```php
use Bitrix\Main\DI\ServiceLocator;
use Bitrix\Main\Validation\Rule\NotEmpty;
use Bitrix\Main\Validation\Rule\PositiveNumber;

final class ArticleDto
{
    public function __construct(
        #[PositiveNumber(groups: ['update'])]
        public ?int $id = null,

        #[NotEmpty]
        public string $title = '',
    )
    {}
}

$service = ServiceLocator::getInstance()->get('main.validation.service');

$dto = new ArticleDto(title: 'News');
$service->validate($dto, 'create')->isSuccess(); // true, правило для id не действует
$service->validate($dto, 'update')->isSuccess(); // false, id не прошел PositiveNumber
```

Вложенные объекты с атрибутом `#[Validatable]` проверяются с той же группой. Параметры действий контроллера проверяются без групп. Сервис применяет все атрибуты и к правилам на параметрах, и к DTO из `ValidationParameter`.

Чтобы собственный атрибут учитывал группы, реализуйте в нем интерфейс `Bitrix\Main\Validation\Rule\ValidateByGroupInterface` с методом `getGroups(): array`. Метод возвращает список групп атрибута, пустой массив означает все группы. Атрибут без этого интерфейса действует во всех группах, даже если в нем есть параметр `groups`. Пример атрибута с группами — в описании интерфейса [`ValidateByGroupInterface`](../api-reference/main/validation/rule/validate-by-group-interface/index.md).

## Как создать собственные валидаторы

Каждый валидатор реализует интерфейс `\Bitrix\Main\Validation\Validator\ValidatorInterface` с методом `public function validate(mixed $value): ValidationResult`.

Валидатор проверяет значение. Он не определяет, относится ли значение к свойству или классу, и не зависит от атрибутов.

### Пример валидатора `MinValueValidator`

1. Класс `MinValueValidator` реализует интерфейс `ValidatorInterface`.

2. Конструктор принимает минимальное значение.

3. Метод `validate()` создает объект `ValidationResult`, проверяет тип и минимальное значение, добавляет найденные ошибки и возвращает результат.

```php
namespace Vendor\Module\Validation\Validator;

use Bitrix\Main\Validation\ValidationError;
use Bitrix\Main\Validation\ValidationResult;
use Bitrix\Main\Validation\Validator\ValidatorInterface;

final class MinValueValidator implements ValidatorInterface
{
    public function __construct(
        private readonly int $min
    )
    {}

    public function validate(mixed $value): ValidationResult
    {
        $result = new ValidationResult();
        if (!is_numeric($value))
        {
            $result->addError(
                new ValidationError(
                    'Значение должно быть числом',
                    failedValidator: $this
                )
            );
            return $result;
        }
        if ($value < $this->min)
        {
            $result->addError(
                new ValidationError(
                    'Значение меньше допустимого минимума',
                    failedValidator: $this
                )
            );
        }
        return $result;
    }
}
```

## Как создать атрибуты валидации

Система поддерживает два типа атрибутов валидации: для свойств и для классов.

### Атрибуты свойств

Атрибуты свойств реализуют интерфейс `\Bitrix\Main\Validation\Rule\PropertyValidationAttributeInterface`. Они используют метод `validateProperty(mixed $propertyValue): ValidationResult` для проверки значений свойств.

Объявляйте атрибут с целями `Attribute::TARGET_PROPERTY | Attribute::TARGET_PARAMETER`. Тогда атрибут можно поставить и на свойство объекта, и на параметр действия контроллера. Если указать только `TARGET_PROPERTY`, атрибут на параметре действия вызовет ошибку PHP `Error` при проверке.

**Пример.** Атрибут проверяет, что значение не равно `1`:

```php
namespace Vendor\Module\Validation\Rule;

use Attribute;
use Bitrix\Main\Validation\Rule\PropertyValidationAttributeInterface;
use Bitrix\Main\Validation\ValidationError;
use Bitrix\Main\Validation\ValidationResult;

#[Attribute(Attribute::TARGET_PROPERTY | Attribute::TARGET_PARAMETER)]
class NotOne implements PropertyValidationAttributeInterface
{
    public function validateProperty(mixed $propertyValue): ValidationResult
    {
        $result = new ValidationResult();
        if ($propertyValue === 1)
        {
            $result->addError(new ValidationError('Значение не должно быть равно 1'));
        }
        return $result;
    }
}
```

Если значение равно `1`, метод `validateProperty` возвращает ошибку.

Если для проверки нужно несколько валидаторов, используйте абстрактный класс `\Bitrix\Main\Validation\Rule\AbstractPropertyValidationAttribute`. Реализуйте метод `getValidators(): array`, чтобы вернуть список валидаторов.

Абстрактный класс вызывает валидаторы по очереди и собирает их ошибки. Если в свойстве `$errorMessage` задан текст, класс заменяет все ошибки одной ошибкой с этим текстом.

**Пример.** Собственный атрибут `Between` проверяет, что значение находится в заданном диапазоне. Он повторяет готовый атрибут `Range` и показывает, как собрать атрибут из нескольких валидаторов:

```php
namespace Vendor\Module\Validation\Rule;

use Attribute;
use Bitrix\Main\Localization\LocalizableMessageInterface;
use Bitrix\Main\Validation\Rule\AbstractPropertyValidationAttribute;
use Bitrix\Main\Validation\Validator\MaxValidator;
use Bitrix\Main\Validation\Validator\MinValidator;

#[Attribute(Attribute::TARGET_PROPERTY | Attribute::TARGET_PARAMETER)]
final class Between extends AbstractPropertyValidationAttribute
{
    public function __construct(
        private readonly int $min,
        private readonly int $max,
        protected string|LocalizableMessageInterface|null $errorMessage = null
    )
    {}

    protected function getValidators(): array
    {
        return [
            new MinValidator($this->min),
            new MaxValidator($this->max),
        ];
    }
}
```

### Атрибуты класса {#class-attributes}

Атрибуты класса реализуют интерфейс `\Bitrix\Main\Validation\Rule\ClassValidationAttributeInterface`. Они используют метод `validateObject(object $object): ValidationResult` для проверки объектов. Метод получает объект целиком, в том числе с неинициализированными свойствами. Перед чтением свойства проверьте его через `ReflectionProperty::isInitialized()`, иначе PHP выбросит ошибку.

**Пример.** Атрибут `MaximumProperties` проверяет количество свойств:

```php
namespace Vendor\Module\Validation\Rule;

use Attribute;
use Bitrix\Main\Localization\LocalizableMessageInterface;
use Bitrix\Main\Validation\Rule\AbstractClassValidationAttribute;
use Bitrix\Main\Validation\ValidationError;
use Bitrix\Main\Validation\ValidationResult;
use ReflectionClass;

#[Attribute(Attribute::TARGET_CLASS)]
class MaximumProperties extends AbstractClassValidationAttribute
{
    public function __construct(
        protected string|LocalizableMessageInterface|null $errorMessage = null
    )
    {}

    public function validateObject(object $object): ValidationResult
    {
        $result = new ValidationResult();
        $properties = (new ReflectionClass($object))->getProperties();

        if (count($properties) > 2)
        {
            $result->addError(new ValidationError('Класс содержит слишком много свойств'));
        }

        return $this->replaceWithCustomError($result);
    }
}
```

Этот атрибут проверяет, что в классе не больше двух свойств. Если условие нарушено, метод вернет ошибку.

### Сообщение об ошибке для атрибута

Абстрактные классы `AbstractPropertyValidationAttribute` и `AbstractClassValidationAttribute` хранят сообщение об ошибке в свойстве `$errorMessage`. Они по-разному применяют его:

-  `AbstractPropertyValidationAttribute` заменяет ошибки валидаторов текстом из `$errorMessage` автоматически,

-  `AbstractClassValidationAttribute` сам ошибки не заменяет. Примите `errorMessage` в конструкторе и верните из `validateObject()` результат метода `replaceWithCustomError($result)`, как в примере `MaximumProperties`.

Готовые атрибуты принимают сообщение в параметре `errorMessage`.

**Пример.** Сообщение передается в конструктор готового атрибута `Range`:

```php
use Bitrix\Main\Validation\Rule\Range;

final class ProductDto
{
    public function __construct(
        #[Range(1, 10, errorMessage: 'Количество должно быть от 1 до 10')]
        public int $quantity
    )
    {}
}
```

Используйте атрибут свойства для проверки одного значения, атрибут класса — для связи между несколькими свойствами, а `#[Validatable]` — для перехода к вложенному объекту.
