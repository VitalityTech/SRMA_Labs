# Лабораторна робота №5 — Архітектура (Component Diagram)

## 1. Мета та рівні архітектури

Компонентна модель B2B CRM об'єднує модель даних (Lab 1), вимоги й прецеденти (Lab 2), діаграми послідовності (Lab 3) та процес створення угоди (Lab 4).

Обрано 5-рівневу модульну архітектуру:
1. **Presentation Layer (Web SPA):** `DealManagementUI`, `ClientManagementUI`, `ProductCatalogUI`, `AuthUI`.
2. **API Layer (Controllers):** `DealController`, `ClientController`, `ProductController`, `AuthController`.
3. **Service Layer:** `DealService`, `ClientService`, `ProductService`, `AuthService`, `NotificationService`, `DealTimeoutScheduler`, `PricingEngine`, `AuditLogService`.
4. **Data Access Layer:** `DealRepository`, `ClientRepository`, `ProductRepository`, `ManagerRepository`.
5. **Database Layer:** `PostgreSQL Database` (3NF: `managers`, `clients`, `deals`, `products`, `deal_products`, `audit_log`).

## 2. Межа системи, зовнішні інтеграції та «Поза обсягом»

- **Усередині `CRM System Boundary`:** усі 5 рівнів CRM.
- **Зовні межі:**
  - Актори з Lab 2: `Manager`, `Client`, `Administrator`.
  - Зовнішня інтеграція: **`Identity Provider (OAuth2 / OIDC)`** — перевірка облікових даних і токенів (`UC-1`, `FR-05`, `S5`, `NFR-03`).
- **Поза обсягом (відповідно до Lab 2, розд. 4):**
  - `Payment Gateway` — фінансові транзакції та онлайн-еквайринг винесені за обсяг у Lab 2 (п. 1), тому залежність `IPaymentApi` прибрано.
  - `Notification Gateway (SMS / Email)` — email/SMS-розсилки відкладені в Lab 2 (п. 2); у процесі Lab 4 повідомлення клієнту та сповіщення менеджеру йдуть у веб-кабінети через внутрішній `NotificationService`.
  - `External ERP / Inventory API` — у Lab 2 немає вимоги на перевірку залишків у сторонній ERP (`S3` перевіряє лише, що список товарів не порожній), тому `IErpInventoryApi` прибрано.

## 3. Інтерфейси компонентів (Provided / Required)

| Компонент | Provided | Required | Цільовий компонент |
|---|---|---|---|
| `DealManagementUI` | — | `IDealAPI` | `DealController` |
| `ClientManagementUI` | — | `IClientAPI`, `IDealAPI` | `ClientController`, `DealController` |
| `ProductCatalogUI` | — | `IProductAPI` | `ProductController` |
| `AuthUI` | — | `IAuthAPI` | `AuthController` |
| `DealController` | `IDealAPI` | `IDealService`, `IAuthService` | `DealService`, `AuthService` |
| `ClientController` | `IClientAPI` | `IClientService` | `ClientService` |
| `ProductController` | `IProductAPI` | `IProductService` | `ProductService` |
| `AuthController` | `IAuthAPI` | `IAuthService` | `AuthService` |
| `DealService` | `IDealService` | `IClientService`, `IProductService`, `IPricingEngine`, `INotificationService`, `IDealTimeoutScheduler`, `IAuditLog`, `IDealRepository` | Відповідні сервіси та репозиторій |
| `ClientService` | `IClientService` | `IClientRepository` | `ClientRepository` |
| `ProductService` | `IProductService` | `IProductRepository` | `ProductRepository` |
| `AuthService` | `IAuthService` | `IManagerRepository`, `IOAuthIdentityApi` | `ManagerRepository`, `Identity Provider` |
| `NotificationService` | `INotificationService` | — | Внутрішні події (`«event»`) у `ClientManagementUI` та `DealManagementUI` |
| `DealTimeoutScheduler` | `IDealTimeoutScheduler` | — | Відлік 3-денного таймера Lab 4 та подія (`«event»`) у `DealService` |
| `PricingEngine` | `IPricingEngine` | — | Розрахунок знижки та суми |
| `AuditLogService` | `IAuditLog` | `ISqlDatabase` | `PostgreSQL Database` (`audit_log`) |
| `*Repository` (4 шт.) | `I*Repository` | `ISqlDatabase` | `PostgreSQL Database` |
| `PostgreSQL Database` | `ISqlDatabase` | — | Збереження даних (ACID, 3NF) |

## 4. Трасування до моделей Lab 1–4

| Компонент / Інтеграція | Lab 1 (Дані) | Lab 2 (Вимоги) | Lab 3 (Sequence) | Lab 4 (Процес) |
|---|---|---|---|---|
| `DealManagementUI` / `DealController` | — | UC-3, FR-01..06, NFR-04/05 | `Manager` → `DealController` (`submitDeal`) | Крок 1: подання заявки |
| `AuthUI` / `AuthController` / `AuthService` | `Manager` | UC-1, FR-05, S5, NFR-03 | `AuthService` (`isAuthenticated`) | Крок 2: перевірка сесії |
| `Identity Provider (OAuth2/OIDC)` | — | UC-1, FR-05, S5, NFR-03 | Перевірка токена в S5 | Крок 2: автентифікація |
| `DealService` | `Deal` | UC-3, FR-01..07, S1–S4 | `DealService` (`createDeal`) | Кроки 3–7: координація угоди |
| `ClientManagementUI` / `ClientController` / `ClientService` / `ClientRepository` | `Client` | UC-2, UC-4, FR-02, S2 | `ClientRepository.findById` | Крок 3 (клієнт), крок 6–7 (кабінет) |
| `ProductCatalogUI` / `ProductController` / `ProductService` / `ProductRepository` | `Product` | UC-5, UC-7, FR-03, S3 | `ProductRepository.findByIds` | Крок 3: гілка товарів |
| `PricingEngine` | `Deal.amount`, `Product.price` | UC-6 Apply Discount | `opt discount` (`applyDiscount`) | Крок 5: сума > 0 |
| `NotificationService` | `Client`, `Manager` | Розширення Lab 4 (без SMS/Email) | Пояснено як доданий крок у Lab 4 | Кроки 6–7: події запиту клієнту й сповіщень менеджеру |
| `DealTimeoutScheduler` | `Deal.status` (`draft`) | Розширення Lab 4 | Пояснено як доданий крок у Lab 4 | Крок 7: 3-денний таймер і подія таймауту |
| `AuditLogService` | `Manager`, `Deal` | NFR-07 (логи >= 90 днів) | Фіксація спроб S1–S5 | Запис результату процесу |
| `DealRepository` / `ManagerRepository` / `PostgreSQL` | Усі 4 сутності (3NF) | FR-01, FR-07, NFR-06 | `Database` (`INSERT deal`) | `INSERT draft`, `UPDATE new/rejected` |

## 5. Критерії прийняття

1. Артефакти (одне джерело моделі): декларативний UML Component Diagram у `model/component-diagram.puml` та рендери `model/component-diagram.png` / `model/component-diagram.svg` (дублікат Mermaid видалено).
2. Є всі 5 рівнів архітектури, чітка межа `CRM System Boundary` із портами (`port`) для зовнішніх з'єднань та інтеграція `Identity Provider`.
3. Для кожного компонента визначені Provided/Required інтерфейси та трасування до Lab 1–4.
4. Залежності `Payment Gateway`, `Notification Gateway (SMS/Email)` та `External ERP` прибрані як такі, що суперечать Lab 2 (Out of Scope).
5. Контролери рівня API звертаються лише до інтерфейсів сервісного шару, без прямих залежностей від репозиторіїв.
6. Компонент `AuditLogService` (`IAuditLog`) покриває NFR-07 із Lab 2 і пише в `PostgreSQL Database`.
7. Зв'язок із процесом Lab 4: `DealTimeoutScheduler` веде 3-денний таймер, `ClientManagementUI` надсилає відповідь клієнта через `IDealAPI` (`DealController`) у `DealService`, а маршрути подій (запит клієнту, відповідь клієнта, таймаут, сповіщення менеджеру) показані пунктиром `«event»` окремо від звичайних залежностей.
