# Лабораторна робота №5 — Архітектура (Component Diagram)

## 1. Загальна структура системи

Компонентна модель B2B CRM зводить докупи модель даних (Lab 1), вимоги й прецеденти (Lab 2), діаграми послідовності (Lab 3) і процес створення угоди (Lab 4).

Система розбита на 5 рівнів:
1. **UI (Web SPA):** `DealManagementUI`, `ClientManagementUI`, `ProductCatalogUI`, `AuthUI`.
2. **API (Controllers):** `DealController`, `ClientController`, `ProductController`, `AuthController`.
3. **Сервіси (Service Layer):** `DealService`, `ClientService`, `ProductService`, `AuthService`, `NotificationService`, `DealTimeoutScheduler`, `PricingEngine`, `AuditLogService`.
4. **Доступ до даних (Repositories):** `DealRepository`, `ClientRepository`, `ProductRepository`, `ManagerRepository`.
5. **БД:** `PostgreSQL RDBMS` (3NF: `managers`, `clients`, `deals`, `products`, `deal_products`, `audit_log`).

## 2. Межа системи, інтеграції та «Поза обсягом»

- **Усередині `CRM System Boundary`:** усі 5 рівнів CRM. Зовнішні з'єднання проходять через порти на межі системи (`ManagerWeb`, `ClientWeb`, `AdminWeb` та `OAuth2 / OIDC`).
- **Зовні межі:**
  - Користувачі (Lab 2): `Manager`, `Client`, `Administrator`.
  - Зовнішня система: **`Identity Provider (OAuth2 / OIDC)`** — перевірка логіну й токенів (`UC-1`, `FR-05`, `S5`, `NFR-03`).
- **Що винесено за обсяг (за Lab 2, розд. 4):**
  - `Payment Gateway` — оплати й еквайринг у Lab 2 поза обсягом, тому `IPaymentApi` прибрано.
  - `Notification Gateway (SMS / Email)` — SMS і email відкладені в Lab 2; у процесі Lab 4 повідомлення клієнту й сповіщення менеджеру йдуть у веб-кабінети через внутрішній `NotificationService`.
  - `External ERP / Inventory API` — у Lab 2 немає вимоги перевіряти складські залишки в ERP (`S3` перевіряє лише, чи обрано товари), тому `IErpInventoryApi` прибрано.

## 3. Інтерфейси (Provided / Required)

| Компонент | Provided | Required | Куди звертається |
|---|---|---|---|
| `DealManagementUI` | — | `IDealAPI` | `DealController` |
| `ClientManagementUI` | — | `IClientAPI`, `IDealAPI` | `ClientController`, `DealController` + подія (`«event»`) у `DealService` |
| `ProductCatalogUI` | — | `IProductAPI` | `ProductController` |
| `AuthUI` | — | `IAuthAPI` | `AuthController` |
| `DealController` | `IDealAPI` | `IDealService`, `IAuthService` | `DealService`, `AuthService` |
| `ClientController` | `IClientAPI` | `IClientService` | `ClientService` |
| `ProductController` | `IProductAPI` | `IProductService` | `ProductService` |
| `AuthController` | `IAuthAPI` | `IAuthService` | `AuthService` |
| `DealService` | `IDealService` | `IClientService`, `IProductService`, `IPricingEngine`, `INotificationService`, `IDealTimeoutScheduler`, `IAuditLog`, `IDealRepository` | Сервіси й репозиторій угод |
| `ClientService` | `IClientService` | `IClientRepository` | `ClientRepository` |
| `ProductService` | `IProductService` | `IProductRepository` | `ProductRepository` |
| `AuthService` | `IAuthService` | `IManagerRepository`, `IOAuthIdentityApi` | `ManagerRepository`, `Identity Provider` |
| `NotificationService` | `INotificationService` | — | Події `«event»` у `ClientManagementUI` і `DealManagementUI` |
| `DealTimeoutScheduler` | `IDealTimeoutScheduler` | — | Таймер 3 дні (Lab 4) і подія `«event»` у `DealService` |
| `PricingEngine` | `IPricingEngine` | — | Розрахунок знижки й суми |
| `AuditLogService` | `IAuditLog` | `ISqlDatabase` | `PostgreSQL` (`audit_log`) |
| 4 репозиторії (`*Repository`) | `I*Repository` | `ISqlDatabase` | `PostgreSQL` |
| `PostgreSQL RDBMS` | `ISqlDatabase` | — | Збереження даних (3NF) |

## 4. Трасування до Lab 1–4

| Компонент / Інтеграція | Lab 1 (Дані) | Lab 2 (Вимоги) | Lab 3 (Sequence) | Lab 4 (Процес) |
|---|---|---|---|---|
| `DealManagementUI` / `DealController` | — | UC-3, FR-01..06, NFR-04/05 | `Manager` → `DealController` (`submitDeal`) | Крок 1: подання заявки |
| `AuthUI` / `AuthController` / `AuthService` | `Manager` | UC-1, FR-05, S5, NFR-03 | `AuthService` (`isAuthenticated`) | Крок 2: перевірка входу |
| `Identity Provider (OAuth2/OIDC)` | — | UC-1, FR-05, S5, NFR-03 | Перевірка токена в S5 | Крок 2: автентифікація |
| `DealService` | `Deal` | UC-3, FR-01..07, S1–S4 | `DealService` (`createDeal`) | Кроки 3–7: логіка угоди |
| `ClientManagementUI` / `ClientController` / `ClientService` / `ClientRepository` | `Client` | UC-2, UC-4, FR-02, S2 | `ClientRepository.findById` | Крок 3 (клієнт), кроки 6–7 (кабінет) |
| `ProductCatalogUI` / `ProductController` / `ProductService` / `ProductRepository` | `Product` | UC-5, UC-7, FR-03, S3 | `ProductRepository.findByIds` | Крок 3: перевірка товарів |
| `PricingEngine` | `Deal.amount`, `Product.price` | UC-6 Apply Discount | `opt discount` (`applyDiscount`) | Крок 5: сума > 0 |
| `NotificationService` | `Client`, `Manager` | Додано в Lab 4 (без SMS/Email) | Пояснено як доданий крок у Lab 4 | Кроки 6–7: запит клієнту й сповіщення |
| `DealTimeoutScheduler` | `Deal.status` (`draft`) | Додано в Lab 4 | Пояснено як доданий крок у Lab 4 | Крок 7: таймер 3 дні |
| `AuditLogService` | `Manager`, `Deal` | NFR-07 (логи >= 90 днів) | Фіксація спроб S1–S5 | Запис результату процесу |
| `DealRepository` / `ManagerRepository` / `PostgreSQL` | Усі 4 сутності (3NF) | FR-01, FR-07, NFR-06 | `Database` (`INSERT deal`) | `INSERT draft`, `UPDATE new/rejected` |

## 5. Критерії прийняття

1. Одне джерело моделі: UML Component Diagram у `model/component-diagram.puml` і рендери `model/component-diagram.png` / `model/component-diagram.svg` (дублікат Mermaid видалено).
2. Є всі 5 рівнів, чітка межа `CRM System Boundary` з портами (`portin` / `portout`) та інтеграція `Identity Provider`.
3. Визначені Provided/Required інтерфейси (lollipop/socket) і трасування кожного компонента до Lab 1–4.
4. `Payment Gateway`, `Notification Gateway (SMS/Email)` та `External ERP` прибрано, бо вони виходять за межі Lab 2 (Out of Scope).
5. Контролери викликають тільки сервіси, без прямих звернень до репозиторіїв.
6. `AuditLogService` (`IAuditLog`) закриває NFR-07 із Lab 2 і пише логи в `PostgreSQL`.
7. Зв'язок із Lab 4: `DealTimeoutScheduler` веде 3-денний таймер, `ClientManagementUI` передає відповідь клієнта через `IDealAPI` (`DealController`) у `DealService`, а всі 4 події (запит клієнту, відповідь клієнта, таймаут, сповіщення менеджеру) винесені окремим пунктиром `«event»`.
