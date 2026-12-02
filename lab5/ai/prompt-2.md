# Промпт 2 — Генерація компонентної діаграми

> **Примітка щодо історії (збереження дослівного сліду):**
> - Здана 22.11 о 23:59 UTC модель у PR #4 — це коміт `4bb2b9e` (він уже мав суворе розшарування без прямого зв'язку `DealController → DealRepository` і тримав `Notification Gateway` зовні `CRM System Boundary`, але ще не мав `AuditLogService` для NFR-07).
> - Перший блок нижче (`c5bffc1`, де з'явилися ці дві штучні помилки) був закомічений 23.11 о 00:46 UTC уже **після** першої здачі (після `force-push` до `4bb2b9e`) і до зданої версії не належить.
> - Попередні записи збережено без видалення; актуальна генерація єдиної PlantUML-моделі після відгуку викладача від 25.11 дописана нижче.

**Задача для AI:** Згенерувати код компонентної діаграми в синтаксисі Mermaid за специфікацією `spec.md`.

**Промпт:**

> На основі моєї специфікації `spec.md` згенеруй компонентну діаграму в синтаксисі Mermaid (`flowchart TB`). Відобрази межу системи `CRM System Boundary`, 5 внутрішніх рівнів (UI, API Controllers, Services, Repositories, PostgreSQL Database), зовнішні інтеграції за межею системи, користувачів (Manager, Client, Admin) та підпиши інтерфейси на зв'язках.
>
> ```markdown
# Специфікація архітектури (Component Diagram) — B2B CRM (Лабораторна робота 5)

## 1. Мета та архітектурний підхід

Мета — побудувати компонентну модель архітектури B2B CRM-системи, яка об'єднує модель даних (Lab 1), функціональні та нефункціональні вимоги (Lab 2), діаграми послідовності (Lab 3) та процес створення угоди (Lab 4).

Обрано **багаторівневу модульну архітектуру (5 рівнів)**:
1. **Рівень UI (Presentation Layer)** — веб-клієнт (SPA) для менеджера, клієнта та адміністратора.
2. **Рівень API (Backend Controllers)** — приймання HTTP/REST запитів і первинна маршрутизація.
3. **Рівень сервісів (Service Layer)** — бізнес-логіка створення угод, валідації клієнтів і товарів, розрахунку знижок та відправки сповіщень.
4. **Рівень доступу до даних (Data Access Layer)** — репозиторії для роботи з сутностями домену.
5. **Рівень бази даних (Database Layer)** — реляційна СУБД PostgreSQL зі схемою даних за 3NF.

## 2. Межа системи (System Boundary) та зовнішні інтеграції

- **Усередині межі системи (`CRM System Boundary`):** усі модулі UI, API-контролери, доменні сервіси, репозиторії та реляційна база даних CRM.
- **Зовні межі системи:**
  - **Користувачі (Actors):** `Manager`, `Client`, `Administrator` (із Lab 2).
  - **Зовнішні сервіси (External Integrations):**
    1. `Identity Provider (OAuth2 / OIDC)` — перевірка облікових даних і видача токенів (NFR-03, сценарій S5).
    2. `Notification Gateway (SMS / Email)` — зовнішній шлюз доставки повідомлення клієнту «Підтвердьте умови угоди» (крок 6 із процесу Lab 4).
    3. `Payment Gateway` — зовнішній платіжний шлюз для оплати рахунків за угодами.
    4. `External ERP / Inventory API` — зовнішня складська система для звірки наявності товарів.

## 3. Внутрішні компоненти за рівнями

### 3.1 Рівень UI (Presentation Layer)
- `DealManagementUI` — форма створення та перегляду угод менеджером (UC-3, UC-8).
- `ClientManagementUI` — робота з клієнтами та кабінет підтвердження умов угоди клієнтом (UC-2, Lab 4).
- `ProductCatalogUI` — вибір товарів із каталогу (UC-5, UC-7).
- `AuthUI` — сторінка входу та керування сесією (UC-1, S5).

### 3.2 Рівень API / Backend Controllers
- `DealController` — приймає запити на створення та перегляд угод (`submitDeal` із Lab 3).
- `ClientController` — обробляє запити щодо клієнтів.
- `ProductController` — обробляє запити до каталогу товарів.
- `AuthController` — вхід у систему та перевірка токенів.

### 3.3 Рівень сервісів (Service Layer)
- `DealService` — координує створення угоди (`createDeal` із Lab 3): перевіряє клієнта, товари, суму угоди, викликає розрахунок знижки, зберігає угоду та ініціює сповіщення клієнту.
- `ClientService` — бізнес-перевірка клієнта.
- `ProductService` — перевірка обраних товарів та звірка залишків із зовнішнім ERP.
- `AuthService` — перевірка автентифікації та ролей (`isAuthenticated` із S5 у Lab 3).
- `NotificationService` — формування та відправка повідомлення клієнту для підтвердження умов угоди (крок 6 із Lab 4).
- `PricingEngine` — розрахунок суми угоди та застосування знижки (`applyDiscount` із UC-6 Lab 2 та `opt`-фрагмента S1 у Lab 3).

### 3.4 Рівень доступу до даних (Data Access Layer)
- `DealRepository` — збереження та читання сутності `Deal` і зв'язків із товарами.
- `ClientRepository` — пошук клієнтів (`findById` із Lab 3).
- `ProductRepository` — пошук товарів за списком ідентифікаторів (`findByIds` із Lab 3).
- `ManagerRepository` — доступ до даних менеджерів (`Manager` із Lab 1).

### 3.5 Рівень бази даних (Database Layer)
- `PostgreSQL Database` — зберігає таблиці сутностей `Manager`, `Client`, `Deal`, `Product` (відповідно до ER-моделі Lab 1 та NFR-06 із Lab 2).

## 4. Інтерфейси компонентів (Provided / Required)

| Компонент | Provided-інтерфейс (надає) | Required-інтерфейс (потребує) | Цільовий компонент | Призначення |
|---|---|---|---|---|
| `DealManagementUI` | — | `IDealAPI` | `DealController` | Відправка заявки на створення угоди (HTTPS/REST) |
| `ClientManagementUI` | — | `IClientAPI` | `ClientController` | Перегляд клієнтів та відповідь на умови угоди |
| `ProductCatalogUI` | — | `IProductAPI` | `ProductController` | Отримання переліку товарів |
| `AuthUI` | — | `IAuthAPI` | `AuthController` | Автентифікація користувача |
| `DealController` | `IDealAPI` | `IDealService`, `IAuthService` | `DealService`, `AuthService` | Перевірка сесії та делегування створення угоди |
| `ClientController` | `IClientAPI` | `IClientService` | `ClientService` | Запити по клієнтах |
| `ProductController` | `IProductAPI` | `IProductService` | `ProductService` | Запити по товарах |
| `AuthController` | `IAuthAPI` | `IAuthService` | `AuthService` | Логін та перевірка сесії |
| `DealService` | `IDealService` | `IClientService`, `IProductService`, `IPricingEngine`, `INotificationService`, `IDealRepository`, `IPaymentApi` | Відповідні сервіси, репозиторій та Payment Gateway | Повний цикл валідації, збереження та сповіщення по угоді |
| `ClientService` | `IClientService` | `IClientRepository` | `ClientRepository` | Перевірка існування клієнта |
| `ProductService` | `IProductService` | `IProductRepository`, `IErpInventoryApi` | `ProductRepository`, `External ERP API` | Перевірка товарів у БД та залишків у ERP |
| `AuthService` | `IAuthService` | `IManagerRepository`, `IOAuthIdentityApi` | `ManagerRepository`, `Identity Provider` | Перевірка користувача та OAuth2/OIDC токена |
| `NotificationService` | `INotificationService` | `IMessageGatewayApi` | `Notification Gateway` | Відправка клієнту запиту на підтвердження умов |
| `PricingEngine` | `IPricingEngine` | — | — | Обчислення знижки та фінальної суми угоди |
| `DealRepository` | `IDealRepository` | `ISqlDatabase` | `PostgreSQL Database` | SQL-запити до таблиці угод |
| `ClientRepository` | `IClientRepository` | `ISqlDatabase` | `PostgreSQL Database` | SQL-запити до таблиці клієнтів |
| `ProductRepository` | `IProductRepository` | `ISqlDatabase` | `PostgreSQL Database` | SQL-запити до таблиці товарів |
| `ManagerRepository` | `IManagerRepository` | `ISqlDatabase` | `PostgreSQL Database` | SQL-запити до таблиці менеджерів |
| `PostgreSQL Database` | `ISqlDatabase` | — | — | Транзакційне збереження даних (ACID) |

## 5. Трасування до моделей Lab 1–4

| Компонент (Lab 5) | Дані (Lab 1) | Вимоги (Lab 2) | Взаємодія (Lab 3) | Процес (Lab 4) |
|---|---|---|---|---|
| `DealManagementUI` | — | UC-3, NFR-04, NFR-05 | Актор `Manager` | Крок 1: подання заявки |
| `DealController` | — | FR-01..FR-06 | `DealController` (`submitDeal`) | Приймання заявки |
| `AuthController` / `AuthService` | `Manager` | UC-1, FR-05, S5, NFR-03 | `AuthService` (`isAuthenticated`) | Крок 2: перевірка автентифікації |
| `DealService` | `Deal` | UC-3, FR-01, FR-04, FR-06, S1–S4 | `DealService` (`createDeal`) | Кроки 3–7: координація процесу |
| `ClientService` / `ClientRepository` | `Client` | UC-2, UC-4, FR-02, S2 | `ClientRepository` (`findById`) | Крок 3: гілка перевірки клієнта |
| `ProductService` / `ProductRepository` | `Product` | UC-5, UC-7, FR-03, S3 | `ProductRepository` (`findByIds`) | Крок 3: гілка перевірки товарів |
| `PricingEngine` | `Deal.amount`, `Product.price` | UC-6 Apply Discount | `opt discount` (`applyDiscount`) | Крок 5: перевірка й розрахунок суми |
| `NotificationService` | `Client.contact_email` | — | — | Крок 6: повідомлення клієнту |
| `DealRepository` | `Deal`, зв'язок `Deal–Product` | FR-01, FR-07, NFR-06 | `INSERT deal` | Крок 7: збереження угоди (`new` / `draft`) |
| `PostgreSQL Database` | Усі 4 сутності (3NF) | NFR-06 | `Database` | Збереження стану угоди |

## 6. Критерії прийняття

1. Артефакти: декларативний опис компонентної діаграми у `model/component-diagram.mmd` (та `model/component-diagram.puml`) і графічний рендер у `model/component-diagram.png`.
2. Присутні всі 5 рівнів архітектури (UI, API, сервіси, Data Access, БД) та зовнішні інтеграції.
3. Визначено Provided та Required інтерфейси між компонентами.
4. Кожен компонент трасується до попередніх моделей (Lab 1–4).
> ```

**Відповідь AI:**

Ось згенерований код компонентної діаграми у Mermaid:

```mermaid
flowchart TB
classDef actorStyle fill:#e1f5fe,stroke:#0288d1,stroke-width:2px,color:#01579b;
classDef uiStyle fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px,color:#4a148c;
classDef apiStyle fill:#e8f5e9,stroke:#388e3c,stroke-width:2px,color:#1b5e20;
classDef serviceStyle fill:#fff3e0,stroke:#f57c00,stroke-width:2px,color:#e65100;
classDef repoStyle fill:#ede7f6,stroke:#512da8,stroke-width:2px,color:#311b92;
classDef dbStyle fill:#eceff1,stroke:#455a64,stroke-width:2px,color:#263238;
classDef extStyle fill:#ffebee,stroke:#d32f2f,stroke-width:2px,color:#b71c1c;

subgraph Actors ["Користувачі (External Actors)"]
    direction LR
    Manager["Менеджер (Manager)"]:::actorStyle
    Client["Клієнт (Client)"]:::actorStyle
    Admin["Адміністратор (Admin)"]:::actorStyle
end

subgraph CRM_Boundary ["CRM System Boundary (Межа системи)"]
    direction TB

    subgraph UI_Layer ["1. Presentation Layer (Web SPA)"]
        direction LR
        DealUI["DealManagementUI"]:::uiStyle
        ClientUI["ClientManagementUI"]:::uiStyle
        ProductUI["ProductCatalogUI"]:::uiStyle
        AuthUI["AuthUI"]:::uiStyle
    end

    subgraph API_Layer ["2. API / Backend Layer (Controllers)"]
        direction LR
        DC["DealController"]:::apiStyle
        CC["ClientController"]:::apiStyle
        PC["ProductController"]:::apiStyle
        AC["AuthController"]:::apiStyle
    end

    subgraph Service_Layer ["3. Service Layer (Business Logic)"]
        direction TB
        DS["DealService"]:::serviceStyle
        CS["ClientService"]:::serviceStyle
        PS["ProductService"]:::serviceStyle
        AS["AuthService"]:::serviceStyle
        NS["NotificationService"]:::serviceStyle
        PE["PricingEngine"]:::serviceStyle
        NotifGW["Notification Gateway<br/>(Twilio / SendGrid)"]:::serviceStyle
    end

    subgraph DAL_Layer ["4. Data Access Layer (Repositories)"]
        direction LR
        DRepo["DealRepository"]:::repoStyle
        CRepo["ClientRepository"]:::repoStyle
        PRepo["ProductRepository"]:::repoStyle
        MRepo["ManagerRepository"]:::repoStyle
    end

    subgraph DB_Layer ["5. Database Layer (PostgreSQL - 3NF)"]
        DB[("PostgreSQL Database<br/>deals, clients, products, managers")]:::dbStyle
    end
end

subgraph Ext_Boundary ["Зовнішні інтеграції (External Integrations)"]
    direction LR
    IdP["Identity Provider<br/>(OAuth2 / OIDC)"]:::extStyle
    PayGW["Payment Gateway<br/>(Stripe / LiqPay)"]:::extStyle
    ErpAPI["External ERP / Inventory API"]:::extStyle
end

Manager --> DealUI
Manager --> ProductUI
Client --> ClientUI
Admin --> AuthUI

DealUI -->|"IDealAPI"| DC
ClientUI -->|"IClientAPI"| CC
ProductUI -->|"IProductAPI"| PC
AuthUI -->|"IAuthAPI"| AC

DC -->|"IDealService"| DS
DC -->|"IDealRepository"| DRepo
DC -->|"IAuthService"| AS
CC -->|"IClientService"| CS
PC -->|"IProductService"| PS
AC -->|"IAuthService"| AS

DS -->|"IClientService"| CS
DS -->|"IProductService"| PS
DS -->|"IPricingEngine"| PE
DS -->|"INotificationService"| NS
DS -->|"IDealRepository"| DRepo

CS -->|"IClientRepository"| CRepo
PS -->|"IProductRepository"| PRepo
AS -->|"IManagerRepository"| MRepo
NS -->|"IMessageGatewayApi"| NotifGW

DRepo -->|"ISqlDatabase"| DB
CRepo -->|"ISqlDatabase"| DB
PRepo -->|"ISqlDatabase"| DB
MRepo -->|"ISqlDatabase"| DB

AS -.->|"IOAuthIdentityApi"| IdP
DS -.->|"IPaymentApi"| PayGW
PS -.->|"IErpInventoryApi"| ErpAPI
```

---

## Повторна генерація після додавання критеріїв 5–7 у spec.md

**Промпт:**

> Перегенеруй компонентну діаграму за оновленою специфікацією `spec.md` (з урахуванням критеріїв 5, 6, 7):
> 1. Прибери прямий зв'язок `DealController -> DealRepository` (контролер звертається лише до `IDealService` та `IAuthService`).
> 2. Винеси `Notification Gateway (Twilio / SendGrid)` із внутрішнього контуру `CRM System Boundary` у зовнішній блок `External Integrations`.
> 3. Додай у `Service Layer` компонент `AuditLogService` з інтерфейсом `IAuditLog` від `DealService` та підключенням `ISqlDatabase` до `PostgreSQL Database` (NFR-07). Також надай декларативний опис у PlantUML (`model/component-diagram.puml`).
>
> ```markdown
# Специфікація архітектури (Component Diagram) — B2B CRM (Лабораторна робота 5)

## 1. Мета та архітектурний підхід

Мета — побудувати компонентну модель архітектури B2B CRM-системи, яка об'єднує модель даних (Lab 1), функціональні та нефункціональні вимоги (Lab 2), діаграми послідовності (Lab 3) та процес створення угоди (Lab 4).

Обрано **багаторівневу модульну архітектуру (5 рівнів)**:
1. **Рівень UI (Presentation Layer)** — веб-клієнт (SPA) для менеджера, клієнта та адміністратора.
2. **Рівень API (Backend Controllers)** — приймання HTTP/REST запитів і первинна маршрутизація.
3. **Рівень сервісів (Service Layer)** — бізнес-логіка створення угод, валідації клієнтів і товарів, розрахунку знижок та відправки сповіщень.
4. **Рівень доступу до даних (Data Access Layer)** — репозиторії для роботи з сутностями домену.
5. **Рівень бази даних (Database Layer)** — реляційна СУБД PostgreSQL зі схемою даних за 3NF.

## 2. Межа системи (System Boundary) та зовнішні інтеграції

- **Усередині межі системи (`CRM System Boundary`):** усі модулі UI, API-контролери, доменні сервіси, репозиторії та реляційна база даних CRM.
- **Зовні межі системи:**
  - **Користувачі (Actors):** `Manager`, `Client`, `Administrator` (із Lab 2).
  - **Зовнішні сервіси (External Integrations):**
    1. `Identity Provider (OAuth2 / OIDC)` — перевірка облікових даних і видача токенів (NFR-03, сценарій S5).
    2. `Notification Gateway (SMS / Email)` — зовнішній шлюз доставки повідомлення клієнту «Підтвердьте умови угоди» (крок 6 із процесу Lab 4).
    3. `Payment Gateway` — зовнішній платіжний шлюз для оплати рахунків за угодами.
    4. `External ERP / Inventory API` — зовнішня складська система для звірки наявності товарів.

## 3. Внутрішні компоненти за рівнями

### 3.1 Рівень UI (Presentation Layer)
- `DealManagementUI` — форма створення та перегляду угод менеджером (UC-3, UC-8).
- `ClientManagementUI` — робота з клієнтами та кабінет підтвердження умов угоди клієнтом (UC-2, Lab 4).
- `ProductCatalogUI` — вибір товарів із каталогу (UC-5, UC-7).
- `AuthUI` — сторінка входу та керування сесією (UC-1, S5).

### 3.2 Рівень API / Backend Controllers
- `DealController` — приймає запити на створення та перегляд угод (`submitDeal` із Lab 3).
- `ClientController` — обробляє запити щодо клієнтів.
- `ProductController` — обробляє запити до каталогу товарів.
- `AuthController` — вхід у систему та перевірка токенів.

### 3.3 Рівень сервісів (Service Layer)
- `DealService` — координує створення угоди (`createDeal` із Lab 3): перевіряє клієнта, товари, суму угоди, викликає розрахунок знижки, зберігає угоду та ініціює сповіщення клієнту.
- `ClientService` — бізнес-перевірка клієнта.
- `ProductService` — перевірка обраних товарів та звірка залишків із зовнішнім ERP.
- `AuthService` — перевірка автентифікації та ролей (`isAuthenticated` із S5 у Lab 3).
- `NotificationService` — формування та відправка повідомлення клієнту для підтвердження умов угоди (крок 6 із Lab 4).
- `PricingEngine` — розрахунок суми угоди та застосування знижки (`applyDiscount` із UC-6 Lab 2 та `opt`-фрагмента S1 у Lab 3).
- `AuditLogService` — фіксація кожної спроби створення угоди в журналі аудиту (`timestamp, actor_id, результат`) зі збереженням >= 90 днів (виконання NFR-07 із Lab 2).

### 3.4 Рівень доступу до даних (Data Access Layer)
- `DealRepository` — збереження та читання сутності `Deal` і зв'язків із товарами.
- `ClientRepository` — пошук клієнтів (`findById` із Lab 3).
- `ProductRepository` — пошук товарів за списком ідентифікаторів (`findByIds` із Lab 3).
- `ManagerRepository` — доступ до даних менеджерів (`Manager` із Lab 1).

### 3.5 Рівень бази даних (Database Layer)
- `PostgreSQL Database` — зберігає таблиці сутностей `Manager`, `Client`, `Deal`, `Product` (відповідно до ER-моделі Lab 1 та NFR-06 із Lab 2).

## 4. Інтерфейси компонентів (Provided / Required)

| Компонент | Provided-інтерфейс (надає) | Required-інтерфейс (потребує) | Цільовий компонент | Призначення |
|---|---|---|---|---|
| `DealManagementUI` | — | `IDealAPI` | `DealController` | Відправка заявки на створення угоди (HTTPS/REST) |
| `ClientManagementUI` | — | `IClientAPI` | `ClientController` | Перегляд клієнтів та відповідь на умови угоди |
| `ProductCatalogUI` | — | `IProductAPI` | `ProductController` | Отримання переліку товарів |
| `AuthUI` | — | `IAuthAPI` | `AuthController` | Автентифікація користувача |
| `DealController` | `IDealAPI` | `IDealService`, `IAuthService` | `DealService`, `AuthService` | Перевірка сесії та делегування створення угоди |
| `ClientController` | `IClientAPI` | `IClientService` | `ClientService` | Запити по клієнтах |
| `ProductController` | `IProductAPI` | `IProductService` | `ProductService` | Запити по товарах |
| `AuthController` | `IAuthAPI` | `IAuthService` | `AuthService` | Логін та перевірка сесії |
| `DealService` | `IDealService` | `IClientService`, `IProductService`, `IPricingEngine`, `INotificationService`, `IAuditLog`, `IDealRepository`, `IPaymentApi` | Відповідні сервіси, репозиторій та Payment Gateway | Повний цикл валідації, аудиту, збереження та сповіщення по угоді |
| `AuditLogService` | `IAuditLog` | `ISqlDatabase` | `PostgreSQL Database` | Запис подій створення угод у таблицю `audit_log` (NFR-07) |
| `ClientService` | `IClientService` | `IClientRepository` | `ClientRepository` | Перевірка існування клієнта |
| `ProductService` | `IProductService` | `IProductRepository`, `IErpInventoryApi` | `ProductRepository`, `External ERP API` | Перевірка товарів у БД та залишків у ERP |
| `AuthService` | `IAuthService` | `IManagerRepository`, `IOAuthIdentityApi` | `ManagerRepository`, `Identity Provider` | Перевірка користувача та OAuth2/OIDC токена |
| `NotificationService` | `INotificationService` | `IMessageGatewayApi` | `Notification Gateway` | Відправка клієнту запиту на підтвердження умов |
| `PricingEngine` | `IPricingEngine` | — | — | Обчислення знижки та фінальної суми угоди |
| `DealRepository` | `IDealRepository` | `ISqlDatabase` | `PostgreSQL Database` | SQL-запити до таблиці угод |
| `ClientRepository` | `IClientRepository` | `ISqlDatabase` | `PostgreSQL Database` | SQL-запити до таблиці клієнтів |
| `ProductRepository` | `IProductRepository` | `ISqlDatabase` | `PostgreSQL Database` | SQL-запити до таблиці товарів |
| `ManagerRepository` | `IManagerRepository` | `ISqlDatabase` | `PostgreSQL Database` | SQL-запити до таблиці менеджерів |
| `PostgreSQL Database` | `ISqlDatabase` | — | — | Транзакційне збереження даних (ACID) |

## 5. Трасування до моделей Lab 1–4

| Компонент (Lab 5) | Дані (Lab 1) | Вимоги (Lab 2) | Взаємодія (Lab 3) | Процес (Lab 4) |
|---|---|---|---|---|
| `DealManagementUI` | — | UC-3, NFR-04, NFR-05 | Актор `Manager` | Крок 1: подання заявки |
| `DealController` | — | FR-01..FR-06 | `DealController` (`submitDeal`) | Приймання заявки |
| `AuthController` / `AuthService` | `Manager` | UC-1, FR-05, S5, NFR-03 | `AuthService` (`isAuthenticated`) | Крок 2: перевірка автентифікації |
| `DealService` | `Deal` | UC-3, FR-01, FR-04, FR-06, S1–S4 | `DealService` (`createDeal`) | Кроки 3–7: координація процесу |
| `ClientService` / `ClientRepository` | `Client` | UC-2, UC-4, FR-02, S2 | `ClientRepository` (`findById`) | Крок 3: гілка перевірки клієнта |
| `ProductService` / `ProductRepository` | `Product` | UC-5, UC-7, FR-03, S3 | `ProductRepository` (`findByIds`) | Крок 3: гілка перевірки товарів |
| `PricingEngine` | `Deal.amount`, `Product.price` | UC-6 Apply Discount | `opt discount` (`applyDiscount`) | Крок 5: перевірка й розрахунок суми |
| `NotificationService` | `Client.contact_email` | — | — | Крок 6: повідомлення клієнту |
| `AuditLogService` | `Manager.manager_id`, `Deal.deal_id` | NFR-07 (журнал аудиту >= 90 днів) | Фіксація результату S1–S5 | Запис результату завершення процесу |
| `DealRepository` | `Deal`, зв'язок `Deal–Product` | FR-01, FR-07, NFR-06 | `INSERT deal` | Крок 7: збереження угоди (`new` / `draft`) |
| `PostgreSQL Database` | Усі 4 сутності (3NF) | NFR-06 | `Database` | Збереження стану угоди |

## 6. Критерії прийняття

1. Артефакти: декларативний опис компонентної діаграми у `model/component-diagram.mmd` (та `model/component-diagram.puml`) і графічний рендер у `model/component-diagram.png`.
2. Присутні всі 5 рівнів архітектури (UI, API, сервіси, Data Access, БД) та зовнішні інтеграції.
3. Визначено Provided та Required інтерфейси між компонентами.
4. Кожен компонент трасується до попередніх моделей (Lab 1–4).
5. Сувора ізоляція рівнів: контролери рівня API взаємодіють виключно з інтерфейсами сервісного шару (`IDealService`, `IClientService`, `IProductService`, `IAuthService`) і не мають прямих залежностей від репозиторіїв (`IDealRepository` тощо).6. Чітка межа системи (`CRM System Boundary`): усі зовнішні провайдери (`Identity Provider`, `Notification Gateway`, `Payment Gateway`, `External ERP API`) розміщуються строго за межами контуру CRM у блоці зовнішніх інтеграцій і підключаються лише через Required-інтерфейси відповідних сервісів.
7. Покриття NFR-07 із Lab 2: у сервісному шарі обов'язково присутній компонент `AuditLogService`, який надає інтерфейс `IAuditLog` для `DealService` і зберігає записи аудиту в `PostgreSQL Database`.
> ```

**Відповідь AI (оновлена модель):**

```mermaid
flowchart TB
classDef actorStyle fill:#e1f5fe,stroke:#0288d1,stroke-width:2px,color:#01579b;
classDef uiStyle fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px,color:#4a148c;
classDef apiStyle fill:#e8f5e9,stroke:#388e3c,stroke-width:2px,color:#1b5e20;
classDef serviceStyle fill:#fff3e0,stroke:#f57c00,stroke-width:2px,color:#e65100;
classDef repoStyle fill:#ede7f6,stroke:#512da8,stroke-width:2px,color:#311b92;
classDef dbStyle fill:#eceff1,stroke:#455a64,stroke-width:2px,color:#263238;
classDef extStyle fill:#ffebee,stroke:#d32f2f,stroke-width:2px,color:#b71c1c;

subgraph Actors ["Користувачі системи (External Actors)"]
    direction LR
    Manager["Менеджер (Manager)"]:::actorStyle
    Client["Клієнт (Client)"]:::actorStyle
    Admin["Адміністратор (Admin)"]:::actorStyle
end

subgraph CRM_Boundary ["CRM System Boundary (Внутрішня межа системи)"]
    direction TB

    subgraph UI_Layer ["1. Presentation Layer (Web Client SPA)"]
        direction LR
        DealUI["DealManagementUI"]:::uiStyle
        ClientUI["ClientManagementUI"]:::uiStyle
        ProductUI["ProductCatalogUI"]:::uiStyle
        AuthUI["AuthUI"]:::uiStyle
    end

    subgraph API_Layer ["2. API / Backend Layer (Controllers)"]
        direction LR
        DC["DealController"]:::apiStyle
        CC["ClientController"]:::apiStyle
        PC["ProductController"]:::apiStyle
        AC["AuthController"]:::apiStyle
    end

    subgraph Service_Layer ["3. Service Layer (Core Business Logic)"]
        direction TB
        DS["DealService"]:::serviceStyle
        CS["ClientService"]:::serviceStyle
        PS["ProductService"]:::serviceStyle
        AS["AuthService"]:::serviceStyle
        NS["NotificationService"]:::serviceStyle
        PE["PricingEngine"]:::serviceStyle
        ALS["AuditLogService"]:::serviceStyle
    end

    subgraph DAL_Layer ["4. Data Access Layer (Repositories)"]
        direction LR
        DRepo["DealRepository"]:::repoStyle
        CRepo["ClientRepository"]:::repoStyle
        PRepo["ProductRepository"]:::repoStyle
        MRepo["ManagerRepository"]:::repoStyle
    end

    subgraph DB_Layer ["5. Database Layer (PostgreSQL - 3NF)"]
        DB[("PostgreSQL Database<br/>deals, clients, products, managers, audit_log")]:::dbStyle
    end
end

subgraph Ext_Boundary ["Зовнішні інтеграції (External Integrations / 3rd-Party SaaS)"]
    direction LR
    IdP["Identity Provider<br/>(Keycloak / Auth0)"]:::extStyle
    NotifGW["Notification Gateway<br/>(Twilio / SendGrid)"]:::extStyle
    PayGW["Payment Gateway<br/>(Stripe / LiqPay)"]:::extStyle
    ErpAPI["External ERP / Inventory API<br/>(Warehouse Stock)"]:::extStyle
end

Manager --> DealUI
Manager --> ProductUI
Client --> ClientUI
Admin --> AuthUI

DealUI -->|"IDealAPI"| DC
ClientUI -->|"IClientAPI"| CC
ProductUI -->|"IProductAPI"| PC
AuthUI -->|"IAuthAPI"| AC

DC -->|"IDealService"| DS
DC -->|"IAuthService"| AS
CC -->|"IClientService"| CS
PC -->|"IProductService"| PS
AC -->|"IAuthService"| AS

DS -->|"IClientService"| CS
DS -->|"IProductService"| PS
DS -->|"IPricingEngine"| PE
DS -->|"INotificationService"| NS
DS -->|"IAuditLog"| ALS
DS -->|"IDealRepository"| DRepo

CS -->|"IClientRepository"| CRepo
PS -->|"IProductRepository"| PRepo
AS -->|"IManagerRepository"| MRepo

DRepo -->|"ISqlDatabase"| DB
CRepo -->|"ISqlDatabase"| DB
PRepo -->|"ISqlDatabase"| DB
MRepo -->|"ISqlDatabase"| DB
ALS -->|"ISqlDatabase"| DB

AS -.->|"IOAuthIdentityApi (OIDC)"| IdP
NS -.->|"IMessageGatewayApi (SMS/Email)"| NotifGW
DS -.->|"IPaymentApi (Webhooks)"| PayGW
PS -.->|"IErpInventoryApi (REST)"| ErpAPI
```


---

## Оновлена генерація єдиної PlantUML-діаграми (після відгуку викладача від 25.11)

**Промпт:**

> За оновленим `lab5/spec.md` (коміти `a8ab3e8`, `7c63db1`, `ec5cfad`) перегенеруй єдину компонентну діаграму у форматі **PlantUML UML2** (`lab5/model/component-diagram.puml`):
> 1. Прибери `Payment Gateway`, `Notification Gateway (SMS/Email)` та `External ERP` (вони винесені в Out of Scope за Lab 2); залиш зовнішню інтеграцію `Identity Provider (OAuth2 / OIDC)`.
> 2. Додай `DealTimeoutScheduler` (`IDealTimeoutScheduler`) для 3-денного таймера з Lab 4, шлях відповіді клієнта `ClientManagementUI` → `IDealAPI` (`DealController`) → `DealService`, і покажи маршрути подій пунктиром `«event»` (Тема 11.8).
> 3. Оформи зовнішні з'єднання на межі `CRM System Boundary` через порти (`portin` / `portout`, Тема 11.6–11.7) і розведи лінії так, щоб підписи не накладалися.

**Відповідь AI:**

```plantuml
@startuml
skinparam componentStyle uml2
skinparam packageStyle rectangle
skinparam nodesep 55
skinparam ranksep 65
skinparam shadowing false
skinparam defaultFontName Arial
skinparam defaultFontSize 12

title UML Component Diagram — B2B CRM Architecture (Lab 5)

actor "Manager" as Manager
actor "Client" as Client
actor "Administrator" as Admin

component "CRM System Boundary" as CRM {

    portin "Manager\nWeb Port" as P_Mgr
    portin "Client\nWeb Port" as P_Cli
    portin "Admin\nWeb Port" as P_Adm
    portout "OAuth2 / OIDC\nPort" as P_OAuth

    package "1. Presentation Layer (Web SPA)" {
        [DealManagementUI] as DealUI
        [ProductCatalogUI] as ProductUI
        [ClientManagementUI] as ClientUI
        [AuthUI] as AuthUI
    }

    package "2. API / Backend Layer (Controllers)" {
        () "IDealAPI" as IDealAPI
        () "IProductAPI" as IProductAPI
        () "IClientAPI" as IClientAPI
        () "IAuthAPI" as IAuthAPI

        [DealController] as DC
        [ProductController] as PC
        [ClientController] as CC
        [AuthController] as AC

        IDealAPI -down- DC
        IProductAPI -down- PC
        IClientAPI -down- CC
        IAuthAPI -down- AC
    }

    package "3. Service Layer (Core Business Logic)" {
        () "IDealService" as IDealService
        () "IClientService" as IClientService
        () "IProductService" as IProductService
        () "IAuthService" as IAuthService
        () "INotificationService" as INotificationService
        () "IDealTimeoutScheduler" as IDealTimeout
        () "IPricingEngine" as IPricingEngine
        () "IAuditLog" as IAuditLog

        [DealService] as DS
        [ClientService] as CS
        [ProductService] as PS
        [AuthService] as AS
        [NotificationService] as NS
        [DealTimeoutScheduler] as DTS
        [PricingEngine] as PE
        [AuditLogService] as ALS

        IDealService -down- DS
        IClientService -down- CS
        IProductService -down- PS
        IAuthService -down- AS
        INotificationService -down- NS
        IDealTimeout -down- DTS
        IPricingEngine -down- PE
        IAuditLog -down- ALS
    }

    package "4. Data Access Layer (Repositories)" {
        () "IDealRepository" as IDealRepo
        () "IClientRepository" as IClientRepo
        () "IProductRepository" as IProductRepo
        () "IManagerRepository" as IManagerRepo

        [DealRepository] as DealRepo
        [ClientRepository] as ClientRepo
        [ProductRepository] as ProductRepo
        [ManagerRepository] as ManagerRepo

        IDealRepo -down- DealRepo
        IClientRepo -down- ClientRepo
        IProductRepo -down- ProductRepo
        IManagerRepo -down- ManagerRepo
    }

    package "5. Database Layer" {
        () "ISqlDatabase" as ISql
        database "PostgreSQL RDBMS (3NF)\ndeals, clients, products,\nmanagers, deal_products, audit_log" as DB
        ISql -down- DB
    }
}

package "External Integrations (Outside Boundary)" {
    () "IOAuthIdentityApi" as IOAuth
    cloud "Identity Provider\n(OAuth2 / OIDC)" as IdP
    IOAuth -down- IdP
}

' Layout helpers to keep layers clean
DealUI -[hidden]right- ProductUI
ProductUI -[hidden]right- ClientUI
ClientUI -[hidden]right- AuthUI

' External Actors -> Boundary Ports -> UI
Manager -down-> P_Mgr : HTTPS
P_Mgr -down-> DealUI : manages deals
P_Mgr -down-> ProductUI : selects products

Client -down-> P_Cli : HTTPS
P_Cli -down-> ClientUI : views & confirms deals

Admin -down-> P_Adm : HTTPS
P_Adm -down-> AuthUI : manages users/roles

' UI -> API Controllers (Required -> Provided)
DealUI -down-( IDealAPI : HTTPS/JSON
ProductUI -down-( IProductAPI : HTTPS/JSON
ClientUI -down-( IClientAPI : HTTPS/JSON
ClientUI -down-( IDealAPI : «event»\nclient reply (accept/reject)
AuthUI -down-( IAuthAPI : HTTPS/JSON

' API Controllers -> Service Layer
DC -down-( IDealService : create / confirm / reject
DC -down-( IAuthService : verify session
PC -down-( IProductService : catalog queries
CC -down-( IClientService : client queries
AC -down-( IAuthService : authenticate

' DealService -> Collaborating Services & Repository
DS -down-( IClientService : validate client
DS -down-( IProductService : validate products
DS -down-( IPricingEngine : apply discount
DS -down-( INotificationService : notify client/manager
DS -down-( IDealTimeout : start / cancel 3d timer
DS -down-( IAuditLog : record attempt (NFR-07)
DS -down-( IDealRepo : persist draft/new/rejected

' Lab 4 Async Event Flows (Topic 11.8)
DTS ..> DS #8e24aa : «event»\n3-day timeout (keep draft)
NS ..> ClientUI #8e24aa : «event»\nconfirm deal terms
NS ..> DealUI #8e24aa : «event»\nresult (new / rejected / draft)

' Services -> Repositories
CS -down-( IClientRepo : findById
PS -down-( IProductRepo : findByIds
AS -down-( IManagerRepo : findManager

' External Integration via Boundary Port
AS -down-> P_OAuth : OIDC / OAuth2
P_OAuth -down-( IOAuth : TLS >= 1.2

' Data Access & Audit -> PostgreSQL
DealRepo -down-( ISql : SQL / ACID
ClientRepo -down-( ISql : SQL / ACID
ProductRepo -down-( ISql : SQL / ACID
ManagerRepo -down-( ISql : SQL / ACID
ALS -down-( ISql : INSERT audit_log

@enduml
```


---

## Уточнення маршруту події відповіді клієнта (Тема 11.8)

**Промпт:**

> У `lab5/model/component-diagram.puml` відділи подію відповіді клієнта (`«event» client reply (accept/reject)`) окремою пунктирною стрілкою `ClientUI ..> DS` від суцільної REST-залежності `ClientUI -down-( IDealAPI` (Тема 11.8).

**Відповідь AI:**

```plantuml
ClientUI -down-( IDealAPI : HTTPS/JSON (submit reply)
...
' Lab 4 Async Event Flows (Topic 11.8)
ClientUI ..> DS #8e24aa : «event»\nclient reply (accept/reject)
DTS ..> DS #8e24aa : «event»\n3-day timeout (keep draft)
NS ..> ClientUI #8e24aa : «event»\nconfirm deal terms
NS ..> DealUI #8e24aa : «event»\nresult (new / rejected / draft)
```
