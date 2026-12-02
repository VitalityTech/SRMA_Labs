# DEFENSE — Лаб 5 (Архітектура: Component Diagram)

## 1. Як модель інтегрує весь ланцюг моделей (Lab 1–4)

Компонентна модель побудована за 5-рівневою схемою (UI → API Controllers → Service Layer → Data Access Repositories → PostgreSQL) із чіткою межею `CRM System Boundary`, портами (`portin` / `portout`) та зовнішньою інтеграцією `Identity Provider (OAuth2 / OIDC)`.

Що узгоджено з попередніми роботами:
- **Lab 1 (Дані):** `PostgreSQL RDBMS (3NF)` і 4 репозиторії (`DealRepository`, `ClientRepository`, `ProductRepository`, `ManagerRepository`) відповідають сутностям `Deal`, `Client`, `Product`, `Manager` (плюс таблиця `audit_log` для NFR-07).
- **Lab 2 (Вимоги та Out of Scope):**
  - актори `Manager`, `Client`, `Administrator` підключені через вхідні порти межі до відповідних UI-модулів;
  - `UC-3 Create Deal` (FR-01..FR-07, S1–S4) іде через `DealManagementUI` → `DealController` → `DealService`;
  - `UC-6 Apply Discount` винесено в `PricingEngine`;
  - `UC-1` / `FR-05` / `S5` / `NFR-03` реалізовані через `AuthController`, `AuthService` і зовнішній `Identity Provider` через порт `OAuth2 / OIDC Port`;
  - `NFR-07` (журнал аудиту >= 90 днів) покрито компонентом `AuditLogService` (`IAuditLog`);
  - `Payment Gateway`, `Notification Gateway (SMS/Email)` та `External ERP` прибрано з моделі й зафіксовано в «Поза обсягом» відповідно до Lab 2 (розд. 4).
- **Lab 3 (Sequence):** учасники S1–S5 (`DealController`, `AuthService`, `DealService`, `ClientRepository`, `ProductRepository`, `Database`) збережені зі своїми напрямками викликів; запис угоди деталізовано через `DealRepository`.
- **Lab 4 (Процес):**
  - паралельна перевірка клієнта й товарів іде через `ClientService` та `ProductService`;
  - 3-денний таймер очікування веде `DealTimeoutScheduler` (`IDealTimeoutScheduler`), який при таймауті надсилає подію `«event»` у `DealService` (статус залишається `draft`);
  - відповідь клієнта йде шляхом `ClientManagementUI` → `IDealAPI` (`DealController`) → `DealService`;
  - запит клієнту й сповіщення менеджеру (`new` / `rejected` / `draft`) показані пунктиром `«event»` від `NotificationService` до `ClientManagementUI` і `DealManagementUI`.

## 2. Що я просив у AI

Специфікацію `spec.md`, рішення щодо інтеграцій, трасування та цей захист формулюю я; AI допомагав перевірити прогалини, згенерувати PlantUML-діаграму та оформити повторний аудит.

| # | Файл | Що просив | Результат |
|---|------|-----------|-----------|
| 1 | `ai/prompt-1.md` | Перевірити `spec.md` на прогалини без генерації діаграми | 4 уточнювальні питання (зокрема про NFR-07 і межу системи); відповіді записані там же |
| 2 | `ai/prompt-2.md` | Згенерувати компонентну діаграму за `spec.md` та оновити її в PlantUML | Додано примітку про історію (`4bb2b9e` vs `c5bffc1`), старе збережено; нижче дописано актуальну генерацію єдиної PlantUML-моделі |
| 3 | `ai/prompt-3.md` | Провести аудит моделі проти `spec.md` та Lab 1–4 | Початковий запис збережено; нижче дописано реальний аудит за відгуком викладача від 25.11 |

## 3. Топ-3 розбіжності (аудит)

Усі три розбіжності нижче виявлено за **відгуком викладача від 25.11** (зафіксовано в `ai/prompt-3.md`). Кожне виправлення внесено окремим комітом у `spec.md` без `force-push`, після чого оновлено модель. *(Реальна історична знахідка першої здачі — додавання `AuditLogService` для NFR-07 — зафіксована в `f1c97eb` / `8e1a103`; здана 22.11 модель `4bb2b9e` не мала штучних помилок із `c5bffc1`, а проміжні коміти `5c8c0f7`–`367edc5` були втрачені через `force-push` 23.11.)*

| № | Розбіжність | Слід | Коміт |
|---|---|---|---|
| 1 | У моделі були зовнішні інтеграції `Payment Gateway`, `Notification Gateway (SMS/Email)` і `External ERP`, що конфліктувало з розділом Out of Scope у Lab 2 та не мало рядків у таблиці трасування | `spec.md` (розд. 2, 4, критерій 4); `ai/prompt-3.md` (п. 1); `ADR-0002` | `a8ab3e8` (spec), `763be6e` (модель), `ac23724` (ADR) |
| 2 | У моделі не було компонента для 3-денного таймера з Lab 4, шляху відповіді від `ClientManagementUI` до `DealService` та пунктирних маршрутів подій `«event»` | `spec.md` (розд. 1, 3, 4, критерій 7); `ai/prompt-3.md` (п. 2) | `7c63db1` (spec), `763be6e` (модель) |
| 3 | Модель дублювалася у двох форматах (Mermaid і PlantUML), на межі `CRM System Boundary` не було портів, а в PlantUML-рендері накладалися підписи | `spec.md` (критерії 1–2); `ai/prompt-2.md`; `ai/prompt-3.md` (п. 3) | `ec5cfad` (spec), `62b4ab2` (ai), `763be6e` (модель), `ac23724` (README) |

## 4. Ключові рішення

- **ADR-0001:** 5-рівнева архітектура з обов'язковим проходженням викликів контролерів через сервісний шар.
- **ADR-0002:** межа `CRM System Boundary` із портами (`portin`/`portout`), збереження лише трасованої зовнішньої інтеграції `Identity Provider (OAuth2 / OIDC)` та винесення `Payment Gateway`, `Notification Gateway (SMS/Email)` і `External ERP` у «Поза обсягом» за Lab 2.

## 5. Перевірка

- **Межа, порти й інтерфейси:** `CRM System Boundary` відокремлює 5 внутрішніх рівнів від 3 акторів і `Identity Provider`; зовнішні з'єднання проходять через порти (`Manager/Client/Admin Web Port`, `OAuth2 / OIDC Port`), Provided/Required інтерфейси показані lollipop/socket, події Lab 4 — пунктиром `«event»`.
- **Єдине джерело та рендер:** залишено один файл моделі `model/component-diagram.puml` (дублікат `.mmd` видалено), рендери `model/component-diagram.png` та `model/component-diagram.svg` перегенеровані й перевірені — підписи не накладаються.
