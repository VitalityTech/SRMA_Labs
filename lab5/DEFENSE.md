# DEFENSE — Лаб 5 (Архітектура: Component Diagram)

## 1. Як модель об'єднує всі попередні роботи (Lab 1–4)

Архітектура B2B CRM розбита на 5 рівнів: UI → контролери API → сервіси → репозиторії → PostgreSQL. Уся система обведена межею `CRM System Boundary`, а зовнішні зв'язки йдуть через порти (`portin` / `portout`).

Що саме узгоджено з Lab 1–4:
- **Lab 1 (Дані):** у `PostgreSQL RDBMS (3NF)` і 4 репозиторіях (`DealRepository`, `ClientRepository`, `ProductRepository`, `ManagerRepository`) відображені всі 4 сутності ER-моделі (`Deal`, `Client`, `Product`, `Manager`), плюс таблиця `audit_log` під NFR-07.
- **Lab 2 (Вимоги й Out of Scope):**
  - актори `Manager`, `Client`, `Administrator` заходять через вхідні порти межі у свої UI-модулі;
  - основний прецедент `UC-3 Create Deal` (FR-01..FR-07, S1–S4) проходить ланцюжком `DealManagementUI` → `DealController` → `DealService`;
  - знижки (`UC-6`) виділені в `PricingEngine`, автентифікація (`UC-1`, `S5`, `NFR-03`) — у `AuthController` / `AuthService` + зовнішній `Identity Provider` через `OAuth2 / OIDC Port`;
  - вимога журналу аудиту (`NFR-07`, >= 90 днів) закрита через `AuditLogService` (`IAuditLog`);
  - `Payment Gateway`, `Notification Gateway (SMS/Email)` і `External ERP` прибрано й записано в «Поза обсягом», бо вони прямо винесені за межі Lab 2 (розд. 4).
- **Lab 3 (Sequence):** усі учасники сценаріїв S1–S5 (`DealController`, `AuthService`, `DealService`, `ClientRepository`, `ProductRepository`, `Database`) і напрямки викликів збережені, а запис угоди в БД іде через `DealRepository`.
- **Lab 4 (Процес):**
  - паралельні перевірки клієнта й товарів делеговані в `ClientService` і `ProductService`;
  - 3-денний таймер очікування відповіді веде `DealTimeoutScheduler` (`IDealTimeoutScheduler`), який по таймауту шле подію `«event»` у `DealService` (угода лишається `draft`);
  - відповідь клієнта йде через `ClientManagementUI` → `IDealAPI` (`DealController`) → `DealService`, а самі 4 події (запит клієнту, відповідь клієнта, таймаут 3 дні, сповіщення менеджеру) показані окремими пунктирними стрілками `«event»`.

## 2. Що я просив у AI

Саму специфікацію `spec.md`, рішення про обсяг інтеграцій, трасування і цей захист формулюю я; AI допомагав шукати прогалини, генерувати код PlantUML і перевіряти розбіжності.

| # | Файл | Що просив | Результат |
|---|------|-----------|-----------|
| 1 | `ai/prompt-1.md` | Знайти прогалини в `spec.md` без генерації діаграми | 4 уточнювальні питання (зокрема про NFR-07 і межу системи); відповіді записані там же |
| 2 | `ai/prompt-2.md` | Згенерувати діаграму за `spec.md`, а потім переробити в один файл PlantUML | Додано примітку про історію (`4bb2b9e` vs `c5bffc1`), старе не видаляв; нижче дописано код єдиної PlantUML-діаграми та правку події відповіді |
| 3 | `ai/prompt-3.md` | Провести аудит моделі проти `spec.md` і Lab 1–4 | Старий запис залишено; нижче дописано реальний аудит за відгуком від 25.11 |

## 3. Топ-3 розбіжності (аудит)

Усі три розбіжності нижче взято з **відгуку викладача від 25.11** (зафіксовано в `ai/prompt-3.md`). Кожну правку в `spec.md` і моделі робив окремими комітами без `force-push`. *(Справжня знахідка з першої здачі — `AuditLogService` для NFR-07 — зафіксована в `f1c97eb` / `8e1a103`; здана 22.11 модель `4bb2b9e` не мала штучних помилок із `c5bffc1`, а проміжні коміти `5c8c0f7`–`367edc5` затерлися після `force-push` 23.11.)*

| № | Розбіжність | Слід | Коміт |
|---|---|---|---|
| 1 | У моделі були зовнішні інтеграції `Payment Gateway`, `Notification Gateway (SMS/Email)` і `External ERP`, хоча Lab 2 виносить їх за обсяг, а в таблиці трасування для них не було рядків | `spec.md` (розд. 2, 4, критерій 4); `ai/prompt-3.md` (п. 1); `ADR-0002` | `a8ab3e8` (spec), `763be6e` (модель), `ac23724` (ADR) |
| 2 | Не було компонента під 3-денний таймер із Lab 4, шляху відповіді від `ClientManagementUI` до `DealService` та окремих пунктирних маршрутів подій `«event»` | `spec.md` (розд. 1, 3, 4, критерій 7); `ai/prompt-3.md` (п. 2) | `7c63db1` (spec), `763be6e` і `4973dcf` (модель) |
| 3 | Модель лежала одразу у двох форматах (Mermaid і PlantUML), на межі системи не було портів, а в PlantUML-рендері накладалися підписи | `spec.md` (критерії 1–2); `ai/prompt-2.md`; `ai/prompt-3.md` (п. 3) | `ec5cfad` (spec), `62b4ab2` (ai), `763be6e` (модель), `ac23724` (README) |

## 4. Ключові рішення

- **ADR-0001:** 5-рівнева архітектура, де контролери працюють тільки через сервісний шар (без прямих звернень до репозиторіїв).
- **ADR-0002:** межа `CRM System Boundary` із портами (`portin` / `portout`), зовні залишено тільки `Identity Provider (OAuth2 / OIDC)`, а `Payment Gateway`, `Notification Gateway (SMS/Email)` і `External ERP` винесено в «Поза обсягом» за Lab 2.

## 5. Перевірка

- **Межа, порти й події:** `CRM System Boundary` чітко відділяє 5 внутрішніх рівнів від 3 акторів і `Identity Provider`; зовнішні зв'язки йдуть через порти (`Manager / Client / Admin Web Port`, `OAuth2 / OIDC Port`), інтерфейси показані lollipop/socket, а всі 4 події Lab 4 — окремим пунктиром `«event»`.
- **Одне джерело та рендер:** залишено один файл моделі `model/component-diagram.puml` (дублікат `.mmd` видалено), рендери `model/component-diagram.png` і `model/component-diagram.svg` оновлені й перевірені — підписи не накладаються.
