# ГардПост (GuardPost) 🛡️

**ГардПост** е уеб приложение за малки и средни частни охранителни фирми. То заменя електронните таблици, в които
ръководителите планират охранителите си, с една система за:

- **обекти** – охраняваните места и колко охранители изисква всеки договор;
- **охранители** – персонал, удостоверения, рангове и потребителски профили;
- **седмичен график** – смени, които **спазват правилата за труд и почивка** (без застъпване, минимум 12 ч. почивка, без смени по време на одобрен отпуск);
- **инциденти** – сигнали от охранителите с хронология на предприетите действия;
- **отпуски** – заявки от охранителите и одобрение от администратор.

Таблото показва в реално време дали всеки активен обект е покрит, а администраторите получават известия на живо
(SignalR), когато охранител подаде сигнал или заявка за отпуск.

> Проект за курса **ASP.NET Advanced** (СофтУни). Започнат в ASP.NET Fundamentals и доразвит с потребители и роли,
> Admin област, Web API + AJAX, SignalR, отпуски, хронология на инцидентите и unit тестове.

---

## Съдържание

1. [Демо профили](#демо-профили)
2. [Функционалности по роли](#функционалности-по-роли)
3. [Технологии](#технологии)
4. [Покриване на изискванията](#покриване-на-изискванията)
5. [Архитектура и слоеве](#архитектура-и-слоеве)
6. [Услуги (Services)](#услуги-services)
7. [База данни](#база-данни)
8. [Валидация](#валидация)
9. [Сигурност](#сигурност)
10. [Обработка на грешки](#обработка-на-грешки)
11. [Web API, AJAX и SignalR](#web-api-ajax-и-signalr)
12. [Зареждане на начални данни (seeding)](#зареждане-на-начални-данни-seeding)
13. [Тестове и покритие](#тестове-и-покритие)
14. [Инсталиране и стартиране](#инсталиране-и-стартиране)
15. [Настройки и променливи на средата](#настройки-и-променливи-на-средата)
16. [Структура на проекта](#структура-на-проекта)
17. [Решения при проектирането](#решения-при-проектирането)

---

## Демо профили

Създават се автоматично при първото стартиране (вижте [seeding](#зареждане-на-начални-данни-seeding)).

| Роля | Имейл | Парола | Свързан охранител |
|------|-------|--------|-------------------|
| Администратор | `admin@gardpost.bg` | `Admin123!` | – |
| Потребител (охранител) | `ivan.petrov@gardpost.bg` | `Guard123!` | Иван Петров, `ОХ-104233` |
| Потребител (охранител) | `maria.koleva@gardpost.bg` | `Guard123!` | Мария Колева, `ОХ-120017` |
| Потребител (охранител) | `georgi.dimitrov@gardpost.bg` | `Guard123!` | Георги Димитров, `ОХ-118540` |

Нов потребител може да се регистрира сам – получава роля „Потребител“, а администратор го свързва с картона на охранител.

## Функционалности по роли

### Гост (без вход)
- Начална страница с представяне на системата, вход и регистрация.

### Потребител (охранител)
| Модул | Възможности |
|-------|-------------|
| **Моята страница** | Смени и отработени часове за месеца, предстоящи смени, последни заявки за отпуск и сигнали. |
| **Моят график** | Седмичен изглед (понеделник–неделя) само с моите смени, навигация по седмици. |
| **Моите сигнали** | Подаване на сигнал за инцидент (обект, сериозност, описание), списък със страниране, детайли с **хронология**, в която охранителят добавя действия чрез AJAX. Администраторите получават известие веднага. |
| **Отпуски** | Заявка за отпуск (вид, период, причина) с проверки за минало, застъпване, максимална продължителност; анулиране на чакаща заявка; известие при одобрение/отказ. |

### Администратор (област `Admin`)
| Модул | Възможности |
|-------|-------------|
| **Табло** | Покритие на обектите в момента (обновява се на всяка минута чрез AJAX), смени за днес, отворени инциденти, брой чакащи отпуски. |
| **Обекти** | Пълен CRUD, търсене, филтър по град и активност, страниране, детайли, „меко“ изтриване (премахва и бъдещите смени). |
| **Охранители** | Пълен CRUD, търсене, филтър по ранг, отработени часове за месеца, проверка за уникално удостоверение още докато се пише (`[Remote]`), „меко“ изтриване. |
| **График** | Пълен CRUD на смени, седмичен изглед, филтри по обект/охранител, бързи бутони 8/12/24 ч., правила: 1–24 ч., без застъпване, ≥ 12 ч. почивка, без одобрен отпуск, само активни обект и охранител. |
| **Инциденти** | Пълен CRUD, филтри по обект, сериозност, статус, търсене, хронология на действията (AJAX), задължително описание на решението при статус „Решен“. |
| **Отпуски** | Списък с филтри, преглед на заявка със **смените, които се застъпват с отпуска**; одобрението е блокирано, докато има такива смени; отказът изисква причина. |
| **Потребители** | Търсене, страниране, даване/отнемане на администраторски права, заключване/отключване на профил, свързване с охранител. Администратор не може да отнеме собствените си права или да заключи себе си. |

## Технологии

- **ASP.NET Core 8 MVC** (C# 12, .NET 8 LTS), Razor изгледи, layout, `@section`, частични изгледи, tag helpers
- **MVC Areas** – отделна област `Admin`
- **Entity Framework Core 8** + **Microsoft SQL Server** – code-first, миграции, Fluent API, глобални филтри
- **ASP.NET Core Identity** – потребители и роли (`Administrator`, `User`), собствени български страници за вход/регистрация, български текстове на грешките (`BulgarianIdentityErrorDescriber`)
- **ASP.NET Core Web API** + **AJAX** (`fetch`)
- **SignalR** – известия в реално време
- **Bootstrap 5** + собствена тема, Bootstrap Icons, Google Fonts – адаптивен дизайн (телефон, таблет, компютър)
- **jQuery Validation Unobtrusive** + собствени адаптери за клиентска валидация
- **xUnit** + **EF Core InMemory** + **coverlet** – unit тестове и покритие
- Вграденият **Dependency Injection** контейнер
- Българска локализация (`bg-BG`) – текстове, дати, имена на дни и месеци

## Покриване на изискванията

| Изискване | Изпълнение |
|-----------|------------|
| ASP.NET Core, .NET 6+ | `net8.0` във всички проекти |
| ≥ 10 изгледа | **40** изгледа + **16** частични изгледа |
| ≥ 5 модела | **7**: `Site`, `Guard`, `Shift`, `Incident`, `IncidentUpdate`, `LeaveRequest`, `ApplicationUser` (+ таблиците на Identity) |
| ≥ 5 контролера | **14**: `Home`, `Account`, `MySchedule`, `Incidents`, `LeaveRequests`, API `IncidentUpdates`, API `DashboardApi`; в `Admin`: `Dashboard`, `Sites`, `Guards`, `Shifts`, `Incidents`, `LeaveRequests`, `Users` |
| Razor, секции, частични изгледи | `_Layout`, `@section Scripts`, `_WeekGridPartial`, `_ShiftTablePartial`, `_IncidentTimelinePartial`, `_LeaveTablePartial`, … |
| SQL Server + EF Core | `GuardPostDbContext : IdentityDbContext<ApplicationUser>`, 2 миграции |
| MVC Areas | `Areas/Admin` – цялото управление, `[Authorize(Roles = "Administrator")]` на ниво базов контролер |
| Адаптивен дизайн | Bootstrap 5 grid, графикът минава от 7 към 2/1 колони |
| Identity с роли User и Administrator | `AddIdentity<ApplicationUser, IdentityRole>`, seeding на ролите и демо профилите |
| AJAX (по желание) | Хронология на инцидентите, обновяване на покритието, проверка на удостоверение (`[Remote]`) |
| Web API (по желание) | `api/incidents/{id}/updates` (GET/POST), `api/dashboard/coverage` (GET) |
| Unit тестове, ≥ 65% от бизнес логиката | Отделен проект `GuardPost.Services.Tests` – 76 теста, покриват всички публични методи на всички услуги (вижте [Тестове](#тестове-и-покритие)) |
| Валидация на клиента, сървъра и в базата | DataAnnotations + jQuery Validation; бизнес правила в услугите; дължини, `NOT NULL`, уникални индекси, външни ключове в базата |
| Страници за 404 и 500 | `Views/Home/HttpError.cshtml` (404/403/400), `Views/Shared/Error.cshtml` (500) |
| Escape на HTML / `<script>` | Razor кодира целия изход; JavaScript използва само `textContent` |
| Dependency Injection | Всички услуги са зад интерфейси (`ServiceCollectionExtensions`) |
| Страниране | Обекти, охранители, инциденти, моите сигнали, отпуски, потребители (`_PaginationPartial`) |
| Търсене / филтри | Във всички списъци |
| Seeding | Обекти, охранители, ~140 смени, инциденти, хронология, отпуски, роли, профили |
| Защита от SQL Injection, XSS, CSRF, parameter tampering | Вижте [Сигурност](#сигурност) |
| Бонуси | SignalR, Web API, собствен дизайн, автоматичен превод на стари данни, български Identity грешки |

## Архитектура и слоеве

```
GuardPost.sln
├── src
│   ├── GuardPost.Web               ASP.NET Core MVC – стартов проект
│   │   ├── Areas/Admin             управление (контролери + изгледи), само за администратори
│   │   ├── Controllers             публична и потребителска част, Account, Api/
│   │   ├── Hubs                    SignalR хъб за известия
│   │   ├── Infrastructure          DI разширения, SignalR нотификатор, български Identity грешки
│   │   ├── Views                   изгледи и споделени частични изгледи
│   │   └── wwwroot                 CSS, JS (AJAX, SignalR, валидация), библиотеки
│   ├── GuardPost.Services.Core     бизнес логика зад интерфейси (Contracts/), проекции (Mapping/)
│   ├── GuardPost.Web.ViewModels    view/input модели, собствени атрибути за валидация
│   ├── GuardPost.Data              DbContext, Fluent API конфигурации, миграции, seeding
│   ├── GuardPost.Data.Models       entity класове, изброени типове, базов клас DeletableEntity
│   └── GuardPost.Common            константи, съобщения, разширения, IDateTimeProvider
└── tests
    └── GuardPost.Services.Tests    xUnit тестове на услугите
```

**Посока на зависимостите:** `Web → Services.Core → Data → Data.Models → Common`.

- **Контролерите** са „тънки“: проверяват входа, извикват услуга и избират изглед или резултат. Не работят с `DbContext`.
- **Услугите** съдържат цялата бизнес логика и достъпа до данни; връщат view модели, не entity класове.
- **Изгледите** получават само view модели.
- **Известията** минават през абстракцията `INotificationService` – услугите и контролерите не знаят за SignalR.
- **Часовникът** е абстрахиран (`IDateTimeProvider`), за да са тестовете детерминирани.

### ООП принципи

| Принцип | Пример |
|---------|--------|
| Капсулиране | `OperationResult` (частен конструктор, фабрични методи), `PagedResult<T>` (изчислими свойства) |
| Наследяване | `DeletableEntity` → `Site`, `Guard`; `BaseController` → `AdminBaseController` → админ контролерите; `ApplicationUser : IdentityUser` |
| Абстракция | Интерфейсите в `Services.Core/Contracts`, `INotificationService`, `IDateTimeProvider`, `IDeletableEntity` |
| Полиморфизъм | `BulgarianIdentityErrorDescriber` пренаписва методите на `IdentityErrorDescriber`; `DateAfterAttribute`/`NotInFutureAttribute` пренаписват `IsValid`; `SignalRNotificationService` реализира `INotificationService` |

## Услуги (Services)

| Услуга | Отговорност |
|--------|-------------|
| `SiteService` | Обекти: списък с филтри и страниране, детайли, CRUD, „меко“ изтриване с премахване на бъдещите смени, падащи списъци |
| `GuardService` | Охранители: списък, отработени часове (с отрязване на смени през границата на месеца), CRUD, уникалност на удостоверението, връзка с потребител |
| `ShiftService` | Седмичен график, CRUD, **бизнес валидация** на смените (активност, продължителност, застъпване, почивка, отпуск) |
| `IncidentService` | Инциденти: филтри, CRUD, сигнали от потребители, „моите сигнали“, проверка на достъпа (собственик/администратор) |
| `IncidentUpdateService` | Хронология на инцидент – четене и добавяне (с защитна валидация) |
| `LeaveRequestService` | Заявки за отпуск: валидация, създаване, анулиране, преглед с конфликтни смени, одобрение/отказ |
| `UserAdminService` | Управление на потребители чрез `UserManager`: роли, заключване, връзка с охранител |
| `DashboardService` | Статистика и покритие на обектите в момента |
| `SignalRNotificationService` (Web) | Изпраща известия на групата на администраторите или на конкретен потребител |

## База данни

```mermaid
erDiagram
    SITE ||--o{ SHIFT : "има"
    GUARD ||--o{ SHIFT : "работи"
    SITE ||--o{ INCIDENT : "се случва на"
    GUARD |o--o{ INCIDENT : "докладва"
    INCIDENT ||--o{ INCIDENT_UPDATE : "хронология"
    GUARD ||--o{ LEAVE_REQUEST : "заявява"
    APPLICATION_USER |o--o| GUARD : "свързан с"
    APPLICATION_USER |o--o{ INCIDENT : "регистрира"
    APPLICATION_USER ||--o{ INCIDENT_UPDATE : "автор"
    APPLICATION_USER |o--o{ LEAVE_REQUEST : "подава / одобрява"

    SITE {
        int Id PK
        nvarchar Name
        nvarchar Address
        nvarchar City
        nvarchar ClientName
        nvarchar ContactPhone
        int RequiredGuardsPerShift
        bit IsActive
        bit IsDeleted
    }
    GUARD {
        int Id PK
        nvarchar FirstName
        nvarchar LastName
        nvarchar LicenseNumber UK
        date HireDate
        int Rank
        bit IsActive
        bit IsDeleted
    }
    SHIFT {
        int Id PK
        int SiteId FK
        int GuardId FK
        datetime2 StartTime
        datetime2 EndTime
        nvarchar Notes
    }
    INCIDENT {
        int Id PK
        int SiteId FK
        int ReportedByGuardId FK
        nvarchar CreatedById FK
        nvarchar Title
        datetime2 OccurredOn
        int Severity
        int Status
    }
    INCIDENT_UPDATE {
        int Id PK
        int IncidentId FK
        nvarchar AuthorId FK
        nvarchar Text
        datetime2 CreatedOn
    }
    LEAVE_REQUEST {
        int Id PK
        int GuardId FK
        date StartDate
        date EndDate
        int Type
        int Status
        nvarchar RequestedById FK
        nvarchar ReviewedById FK
    }
    APPLICATION_USER {
        nvarchar Id PK
        nvarchar Email
        nvarchar FirstName
        nvarchar LastName
        int GuardId FK "уникален"
    }
```

Миграции: `20261009140000_InitialCreate` (домейн таблиците) и `20261028120000_AddIdentityLeaveAndIncidentUpdates`
(Identity, отпуски, хронология). Каскадните правила са подбрани така, че да няма „multiple cascade paths“ в SQL Server.

## Валидация

Валидацията е на три нива: **в браузъра**, **на сървъра** и **в базата данни**.

| Правило | Браузър | Сървър | База |
|---------|:------:|:------:|:----:|
| Задължителни полета, дължини, диапазони, формати (телефон, удостоверение `ОХ-123456`, имейл) | ✔ | ✔ | дължини, `NOT NULL` |
| Уникално удостоверение | ✔ `[Remote]` | ✔ | уникален индекс |
| Край на смяната след началото – `[DateAfter]` | ✔ собствен адаптер | ✔ | – |
| Последен ден на отпуска ≥ първия – `[DateAfter(AllowEqual = true)]` | ✔ | ✔ | – |
| Дата на назначаване / на инцидент не в бъдещето – `[NotInFuture]` | ✔ собствен адаптер | ✔ | – |
| Паролите съвпадат (`[Compare]`), правила за парола | ✔ | ✔ (Identity) | – |
| Описание на решението при „Решен“ (`IValidatableObject`) | – | ✔ | – |
| Смяна 1–24 ч., без застъпване, ≥ 12 ч. почивка, без одобрен отпуск | – | ✔ `ShiftService` | – |
| Отпуск: не в миналото, до 60 дни, до 12 месеца напред, без застъпване | – | ✔ `LeaveRequestService` | – |
| Едно потребителско име / имейл, един профил на охранител | – | ✔ | уникални индекси |

Всички съобщения са на български – включително стандартните грешки на model binding и на Identity.

## Сигурност

| Заплаха | Защита |
|---------|--------|
| **SQL Injection** | Само EF Core с параметризирани заявки; няма ръчно сглобен SQL |
| **XSS** | Razor кодира всеки изход; няма `Html.Raw`; AJAX и SignalR рендерират само чрез `textContent`; връзките от известия се приемат само ако са относителни |
| **CSRF** | Глобален `AutoValidateAntiforgeryTokenAttribute`; AJAX POST изпраща токена в заглавката `RequestVerificationToken` (`[ValidateAntiForgeryToken]` на API) |
| **Parameter tampering** | Потребител отваря само свои сигнали (`CanAccessAsync`) – иначе 404; анулира само свои заявки (филтър по охранител); `id` от пътя се сравнява с `id` от формата |
| **Неоторизиран достъп** | `[Authorize]` / `[Authorize(Roles = "Administrator")]`; цялата Admin област е защитена от базовия контролер |
| **Open redirect** | `Url.IsLocalUrl` при връщане след вход |
| **Brute force** | Заключване на профила след 5 грешни опита (5 минути) |
| **Over-posting** | Отделни input модели, `[BindNever]` за падащите списъци |

## Обработка на грешки

- **500** – `UseExceptionHandler("/Home/Error")` показва `Views/Shared/Error.cshtml` и записва грешката в лога.
- **404 / 403 / 400** – `UseStatusCodePagesWithReExecute("/Home/HttpError?code={0}")` показва `Views/Home/HttpError.cshtml`.
- Липсващ запис (`/Admin/Sites/Details/999`) връща 404, а не изключение.
- Бизнес грешките се връщат като `OperationResult` или `ValidationError` и се показват до полетата, вместо да се хвърлят изключения.
- Известията през SignalR са в `try/catch` – провалено известие не проваля основната операция.
- Подробната страница за разработчици се показва само при `ErrorHandling:ShowDetailedErrors = true` в Development.

## Web API, AJAX и SignalR

| Метод | Адрес | Описание | Достъп |
|-------|-------|----------|--------|
| `GET` | `/api/incidents/{id}/updates` | Хронология на инцидент (JSON) | собственик или администратор |
| `POST` | `/api/incidents/{id}/updates` | Ново действие, тяло `{ "text": "…" }`, заглавка `RequestVerificationToken` | собственик или администратор |
| `GET` | `/api/dashboard/coverage` | Покритие на обектите в момента | администратор |
| `GET` | `/Admin/Guards/CheckLicenseNumber` | Проверка за уникалност (`[Remote]`) | администратор |
| SignalR | `/hubs/notifications` | Метод `notify` `{ title, message, url }` | влезли потребители |

Скриптове: `wwwroot/js/incident-timeline.js`, `dashboard.js`, `notifications.js`, `validation-rules.js`.

## Зареждане на начални данни (seeding)

При стартиране (`Infrastructure/Extensions/WebApplicationExtensions.cs`) последователно се изпълняват:

1. **Миграции** – `Database.MigrateAsync()`.
2. **`DbSeeder`** – 4 обекта (един неактивен) в Стара Загора, Пловдив и Казанлък, 9 охранители (един неактивен),
   ~140 смени от преди 10 дни до 14 дни напред (генерирани по същите правила за почивка и застъпване), 5 инцидента.
   Изпълнява се само върху празна база. Ако базата е от по-стара версия с английски демо данни, те се превеждат автоматично.
3. **`IdentitySeeder`** – ролите `Administrator` и `User`, администратор и трима охранители с профили.
4. **`ActivitySeeder`** – заявки за отпуск (одобрена, чакаща, отказана) и хронология на инцидентите.

Всички стъпки са идемпотентни – повторното стартиране не дублира данни. Всички имена, фирми и телефони са измислени.

## Тестове и покритие

Проект `tests/GuardPost.Services.Tests` – **76 теста** (xUnit + EF Core InMemory, всеки тест работи със собствена база
в паметта и фиксиран часовник `FakeDateTimeProvider`).

| Тестов клас | Какво проверява |
|-------------|-----------------|
| `SiteServiceTests` | филтри, страниране, броячи, детайли, CRUD, меко изтриване, падащи списъци |
| `GuardServiceTests` | филтри, часове през границата на месеца, нормализиране на удостоверението, уникалност (вкл. изтрити), връзка с потребител |
| `ShiftServiceTests` | седмичен изглед, всички правила на валидацията (застъпване, почивка точно 12 ч., отпуск, продължителност, редакция), CRUD |
| `IncidentServiceTests` | филтри и подредба, сигнали от потребители, „моите сигнали“, права за достъп, CRUD |
| `IncidentUpdateServiceTests` | добавяне и подредба, защитна валидация, непознат потребител/инцидент |
| `LeaveRequestServiceTests` | всички правила за заявка, анулиране само на свои чакащи, одобрение блокирано от смени, отказ с причина |
| `DashboardServiceTests` | броячи, покритие, смени за днес, подредба на инцидентите |
| `UserAdminServiceTests` | роли, заключване, свързване с охранител (с реални `UserManager`/`RoleManager`) |
| `CommonAndValidationTests` | помощни методи за дати, атрибути за валидация, `IValidatableObject`, `PagedResult`, `OperationResult` |

Тестват се **всички публични методи на всички услуги**, включително грешните сценарии.

Стартиране на тестовете и измерване на покритието:

```bash
dotnet test
dotnet test --collect:"XPlat Code Coverage"
# HTML отчет (по желание):
dotnet tool install -g dotnet-reportgenerator-globaltool
reportgenerator -reports:"tests/**/coverage.cobertura.xml" -targetdir:"coverage-report" -reporttypes:Html
```

Във Visual Studio: **Test → Run All Tests**.

## Инсталиране и стартиране

### Необходимо

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0) или Visual Studio 2022 (17.8+) с *ASP.NET and web development*
- SQL Server – **LocalDB** (идва с Visual Studio), SQL Server Express/Developer или Docker

### Visual Studio

1. Клонирайте хранилището и отворете `GuardPost.sln`.
2. Стартовият проект е `GuardPost.Web` (ако не е – десен бутон → *Set as Startup Project*).
3. Натиснете **F5**. Базата `GuardPostDb` се създава, миграциите се прилагат и се зареждат демо данни.
4. Влезте с някой от [демо профилите](#демо-профили).

### Команден ред

```bash
git clone <адрес-на-хранилището>
cd GuardPost
dotnet restore
dotnet run --project src/GuardPost.Web
```

Отворете адреса от конзолата (по подразбиране `https://localhost:7119` или `http://localhost:5241`).

### Ръчно прилагане на миграциите (по желание)

```bash
dotnet tool install --global dotnet-ef --version 8.*
dotnet ef database update --project src/GuardPost.Data --startup-project src/GuardPost.Web
```

или в *Package Manager Console* (Default project: `GuardPost.Data`): `Update-Database`.

### Начисто

```bash
dotnet ef database drop --project src/GuardPost.Data --startup-project src/GuardPost.Web
```

При следващото стартиране базата се създава и попълва отново.

## Настройки и променливи на средата

Не са нужни външни услуги или ключове. Единствената задължителна настройка е връзката към базата.

| Настройка (`appsettings.json`) | Променлива на средата | По подразбиране | Описание |
|--------------------------------|-----------------------|-----------------|----------|
| `ConnectionStrings:DefaultConnection` | `ConnectionStrings__DefaultConnection` | `Server=(localdb)\MSSQLLocalDB;Database=GuardPostDb;Trusted_Connection=True;MultipleActiveResultSets=true;TrustServerCertificate=True` | Връзка към SQL Server (Windows удостоверяване към LocalDB) |
| `Database:ApplyMigrationsOnStartup` | `Database__ApplyMigrationsOnStartup` | `true` | Прилага миграциите при стартиране |
| `Database:SeedSampleData` | `Database__SeedSampleData` | `true` | Зарежда демо данни и профили (ролите се създават винаги) |
| `ErrorHandling:ShowDetailedErrors` | `ErrorHandling__ShowDetailedErrors` | `false` | В Development показва подробната страница за грешки вместо страницата за 500 |
| – | `ASPNETCORE_ENVIRONMENT` | `Development` | Среда на изпълнение |

### Друг SQL Server (напр. Docker)

```bash
docker run -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=Your_strong_Passw0rd" -p 1433:1433 -d mcr.microsoft.com/mssql/server:2022-latest
cd src/GuardPost.Web
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=localhost,1433;Database=GuardPostDb;User Id=sa;Password=Your_strong_Passw0rd;TrustServerCertificate=True"
```

> Паролата е само пример за локален контейнер – изберете своя и не я качвайте в хранилището.

## Структура на проекта

| Път | Съдържание |
|-----|-----------|
| `src/GuardPost.Web/Areas/Admin` | 7 контролера и изгледите за администрация |
| `src/GuardPost.Web/Controllers` | Начало, вход/регистрация, моят график, моите сигнали, моите отпуски, `Api/` |
| `src/GuardPost.Web/Views/Shared` | `_Layout` (меню според ролята), частични изгледи, страници за грешки |
| `src/GuardPost.Services.Core` | 8 услуги + интерфейси, проекции, страниране |
| `src/GuardPost.Data` | `GuardPostDbContext`, 7 конфигурации, 2 миграции, 3 seeder-а |
| `tests/GuardPost.Services.Tests` | 9 тестови класа, `TestDb`, `FakeDateTimeProvider` |

## Решения при проектирането

- **„Меко“ изтриване на обекти и охранители** – историята на смените и инцидентите остава вярна; глобалните филтри скриват изтритите записи навсякъде.
- **Одобрението на отпуск е блокирано, докато има смени в периода** – администраторът първо преразпределя смените. Така графикът никога не противоречи на одобрен отпуск.
- **Собствени страници за вход и регистрация** вместо стандартния Identity UI – изцяло на български и в стила на приложението.
- **Ролите се пазят на английски** (`Administrator`, `User`), а в интерфейса се показват на български – имената в кода са стабилни.
- **Известията са абстракция** (`INotificationService`) – бизнес слоят не зависи от SignalR и се тества без него.
- **Часовникът е абстракция** (`IDateTimeProvider`) – тестовете за почивка, отпуски и часове са детерминирани.
- **Хронологията на инцидентите е през API** – страницата не се презарежда, а същите крайни точки могат да се ползват от мобилно приложение.
