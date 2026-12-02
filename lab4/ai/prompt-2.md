# Промпт 2 — Генерація Mermaid Activity-діаграми

> **Примітка щодо історії (збереження дослівного сліду):**
> - Здана 22.11 о 23:59 UTC модель у PR #5 — це коміт `a2451b3` (він уже містив окремі гілки помилок клієнта/товарів до `Join` і гілку таймауту 3 дні, але ще не мав перевірки автентифікації).
> - Перший блок нижче (діаграма з `6a337df`, без автентифікації та без таймауту/розділених помилок) був закомічений 23.11 о 00:43 UTC уже **після** першої здачі (після `force-push` до `a2451b3`) і до зданої версії `a2451b3` не належить.
> - Нічого з попередніх записів не видаляється; актуальні оновлення дописані нижче у хронологічному порядку.

**Задача для AI:** Згенерувати код Mermaid flowchart для Activity-діаграми за специфікацією.

**Промпт:**

> На основі моєї специфікації `spec.md` згенеруй декларативний код Activity-діаграми у синтаксисі Mermaid (`flowchart TD`). Використай `subgraph` для трьох доріжок ролей (Менеджер, Система (CRM), Клієнт), покажи паралельну гілку (`fork` / `join`), умовні розгалуження та обмін повідомленнями з клієнтом.
>
> ```markdown
# Специфікація процесу — B2B CRM (Лабораторна робота 4)

## 1. Обраний процес і зв'язок із попередніми моделями

Обрано бізнес-процес **«Створення комерційної угоди» (Create Deal)**, який деталізує прецедент `UC-3 Create Deal` із Лабораторної роботи №2 та спирається на взаємодію учасників із Лабораторної роботи №3 (`sequence-1-happy.mmd` – `sequence-5-unauthenticated.mmd`).

## 2. Обрана форма діаграми

Обрано **Activity-діаграму (Mermaid flowchart із доріжками ролей / swimlanes)**.

Чому обрано саме цю форму:
- Процес охоплює взаємодію трьох різних учасників (Менеджер, Система CRM, Клієнт), тому доріжки ролей дозволяють чітко розмежувати, хто виконує кожну дію.
- У процесі є одночасна перевірка клієнта та списку товарів, яку природно показати через вузли розгалуження й синхронізації паралельних потоків (`fork` / `join`).
- На відміну від машини станів (яка фокусується на станах одного об'єкта `Deal`), Activity-діаграма краще показує потік дій і передачу повідомлень між учасниками. На відміну від BPMN XML, текстовий Mermaid-опис легко переглядати у Git diff.

## 3. Ролі (учасники процесу)

1. **Менеджер (Manager)** — ініціює створення угоди, передає параметри заявки (клієнт, товари, сума) та отримує підсумкове сповіщення про результат.
2. **Система (CRM)** — перевіряє сесію, виконує паралельну валідацію клієнта й товарів, перевіряє суму угоди, надсилає клієнту запит на підтвердження умов і зберігає угоду.
3. **Клієнт (Client)** — отримує повідомлення від системи та приймає рішення (підтверджує умови, відхиляє їх або не відповідає у встановлений строк).

## 4. Кроки процесу

1. **Початок процесу:** Менеджер подає заявку на створення угоди (вказує `client_id`, перелік `product_ids` та суму `amount`).
2. **Перевірка автентифікації:** Система перевіряє, чи автентифікований менеджер (сценарій S5 із Lab 2/3). Якщо ні — перенаправляє на сторінку входу й завершує процес.
3. **Паралельна перевірка (fork/join):** Система одночасно запускає дві гілки:
   - перевірка існування клієнта в базі (`ClientRepository.findById`);
   - перевірка наявності обраних товарів (`ProductRepository.findByIds`).
4. **Перевірка результатів валідації даних:** Якщо клієнта не знайдено (S2) або список товарів порожній (S3) — система повертає відповідну помилку менеджеру і процес завершується.
5. **Перевірка суми угоди:** Система перевіряє умову `amount > 0` (S4). Якщо сума менша або дорівнює нулю — повертає помилку «Некоректна сума» і процес завершується.
6. **Надсилання повідомлення клієнту:** Система формує та надсилає клієнту повідомлення «Підтвердьте умови угоди».
7. **Очікування та обробка відповіді клієнта:**
   - **Клієнт підтвердив:** Система створює запис угоди зі статусом `new` (S1), повертає менеджеру підтвердження зі згенерованим `deal_id`, процес успішно завершується.
   - **Клієнт відхилив:** Система фіксує відмову (статус `rejected`), повідомляє менеджера про відхилення, процес завершується.
   - **Клієнт не відповів (таймаут 3 дні):** Система не блокує процес назавжди — після спливу таймера угода зберігається як чернетка (`draft`), менеджер отримує сповіщення про очікування, процес штатно завершується.

## 5. Розгалуження, паралельність та повідомлення

- **Умовні розгалуження (if/else):**
  1. Чи автентифікований менеджер? (так / ні)
  2. Чи існує клієнт? (так / ні)
  3. Чи обрано товари? (так / ні)
  4. Чи сума угоди > 0? (так / ні)
  5. Яка реакція клієнта на повідомлення? (підтверджено / відхилено / таймаут 3 дні)
- **Паралельна гілка (fork/join):** одночасне виконання перевірки клієнта та перевірки товарів після успішної автентифікації.
- **Повідомлення:**
  - *Хто надсилає:* Система (CRM).
  - *Хто приймає:* Клієнт.
  - *Зміст:* «Підтвердьте умови угоди».
  - *Що відбувається далі:* при підтвердженні створюється угода (`new`), при відмові — скасовується (`rejected`), при відсутності відповіді протягом 3 днів — процес продовжується без подальшого очікування і зберігає чернетку (`draft`).

## 6. Критерії прийняття

1. Артефакти: декларативний опис у `model/activity-diagram.mmd` та рендер у `model/activity-diagram.png`.
2. Використано рівно одну нотацію (Activity-діаграма з доріжками ролей Менеджер, Система, Клієнт).
3. Усі стани й дії досяжні, кожна гілка має чіткий перехід до кінцевого вузла (немає «дір» чи висячих вузлів).
4. Присутні щонайменше одне розгалуження, одна паралельна гілка (`fork/join`) та одне надсилання повідомлення між учасниками.
> ```

**Відповідь AI:**

Ось код Mermaid flowchart для процесу створення угоди:

```mermaid
flowchart TD
classDef startEnd fill:#d4edda,stroke:#28a745,stroke-width:2px,color:#155724;
classDef failEnd fill:#f8d7da,stroke:#dc3545,stroke-width:2px,color:#721c24;
classDef action fill:#e3f2fd,stroke:#1976d2,stroke-width:2px,color:#0d47a1;
classDef decision fill:#fff3cd,stroke:#ffc107,stroke-width:2px,color:#856404;
classDef sync fill:#e0e0e0,stroke:#616161,stroke-width:3px,color:#212121;
classDef message fill:#f3e5f5,stroke:#8e24aa,stroke-width:2px,color:#4a148c;

subgraph ManagerLane ["Роль: Менеджер"]
    StartNode([Початок]):::startEnd
    SubmitDeal["Подати заявку на створення угоди<br/>(клієнт, товари, сума)"]:::action
    ShowDataError["Отримати помилку:<br/>Некоректні дані заявки"]:::failEnd
    ShowAmountError["Отримати помилку:<br/>Некоректна сума"]:::failEnd
    ManagerSuccess["Отримати підтвердження:<br/>Угода створена"]:::startEnd
    ManagerReject["Отримати сповіщення:<br/>Клієнт відхилив угоду"]:::failEnd
    EndFail([Кінець: Помилка]):::failEnd
    EndSuccess([Кінець: Успіх]):::startEnd
    EndReject([Кінець: Відхилено]):::failEnd
end

subgraph SystemLane ["Роль: Система (CRM)"]
    ForkSync{{"=== Fork: Паралельна перевірка ==="}}:::sync
    CheckClient["Перевірити існування клієнта"]:::action
    CheckProducts["Перевірити наявність товарів"]:::action
    JoinSync{{"=== Join: Злиття перевірок ==="}}:::sync
    ValidData{"Дані валідні?"}:::decision
    CheckAmount{"Сума > 0?"}:::decision
    SendMessage["Надіслати повідомлення клієнту:<br/>Підтвердьте умови угоди"]:::message
    HandleResponse{"Відповідь клієнта"}:::decision
    CreateDealRecord["Створити угоду зі статусом 'new'"]:::action
    SetRejectedStatus["Встановити статус 'rejected'"]:::action
end

subgraph ClientLane ["Роль: Клієнт"]
    ReceiveInvite["Отримати повідомлення:<br/>Підтвердьте умови угоди"]:::message
    ClientDecision{"Рішення клієнта"}:::decision
    SendAccept["Надіслати: Підтверджено"]:::message
    SendDecline["Надіслати: Відхилено"]:::message
end

StartNode --> SubmitDeal
SubmitDeal --> ForkSync

ForkSync --> CheckClient
ForkSync --> CheckProducts
CheckClient --> JoinSync
CheckProducts --> JoinSync

JoinSync --> ValidData
ValidData -- "Ні" --> ShowDataError
ShowDataError --> EndFail
ValidData -- "Так" --> CheckAmount

CheckAmount -- "Ні (<= 0)" --> ShowAmountError
ShowAmountError --> EndFail
CheckAmount -- "Так (> 0)" --> SendMessage

SendMessage -.->|"Повідомлення"| ReceiveInvite
ReceiveInvite --> ClientDecision
ClientDecision -- "Підтвердити" --> SendAccept
ClientDecision -- "Відхилити" --> SendDecline

SendAccept -.->|"Відповідь"| HandleResponse
SendDecline -.->|"Відповідь"| HandleResponse

HandleResponse -- "Підтверджено" --> CreateDealRecord
CreateDealRecord --> ManagerSuccess
ManagerSuccess --> EndSuccess

HandleResponse -- "Відхилено" --> SetRejectedStatus
SetRejectedStatus --> ManagerReject
ManagerReject --> EndReject
```

---

## Повторна генерація після уточнення критеріїв 5–7 у spec.md

**Промпт:**

> Онови Activity-діаграму за доповненою специфікацією `spec.md` (з урахуванням критеріїв 5, 6, 7):
> 1. Додай третю гілку реакції на повідомлення клієнту — подію таймауту (3 дні без відповіді) зі збереженням чернетки `draft` і сповіщенням менеджера.
> 2. Додай ромб перевірки автентифікації `Менеджер автентифікований?` перед `Fork` із переходом на `302 Redirect /login` (сценарій S5).
> 3. Розділи перевірки в паралельних гілках: окремий ромб `Клієнт існує?` (помилка «Клієнта не знайдено») та окремий ромб `Товари є?` (помилка «Товари не обрано»), щоб у `Join` сходилися лише успішні гілки.
>
> ```markdown
# Специфікація процесу — B2B CRM (Лабораторна робота 4)

## 1. Обраний процес і зв'язок із попередніми моделями

Обрано бізнес-процес **«Створення комерційної угоди» (Create Deal)**, який деталізує прецедент `UC-3 Create Deal` із Лабораторної роботи №2 та спирається на взаємодію учасників із Лабораторної роботи №3 (`sequence-1-happy.mmd` – `sequence-5-unauthenticated.mmd`).

## 2. Обрана форма діаграми

Обрано **Activity-діаграму (Mermaid flowchart із доріжками ролей / swimlanes)**.

Чому обрано саме цю форму:
- Процес охоплює взаємодію трьох різних учасників (Менеджер, Система CRM, Клієнт), тому доріжки ролей дозволяють чітко розмежувати, хто виконує кожну дію.
- У процесі є одночасна перевірка клієнта та списку товарів, яку природно показати через вузли розгалуження й синхронізації паралельних потоків (`fork` / `join`).
- На відміну від машини станів (яка фокусується на станах одного об'єкта `Deal`), Activity-діаграма краще показує потік дій і передачу повідомлень між учасниками. На відміну від BPMN XML, текстовий Mermaid-опис легко переглядати у Git diff.

## 3. Ролі (учасники процесу)

1. **Менеджер (Manager)** — ініціює створення угоди, передає параметри заявки (клієнт, товари, сума) та отримує підсумкове сповіщення про результат.
2. **Система (CRM)** — перевіряє сесію, виконує паралельну валідацію клієнта й товарів, перевіряє суму угоди, надсилає клієнту запит на підтвердження умов і зберігає угоду.
3. **Клієнт (Client)** — отримує повідомлення від системи та приймає рішення (підтверджує умови, відхиляє їх або не відповідає у встановлений строк).

## 4. Кроки процесу

1. **Початок процесу:** Менеджер подає заявку на створення угоди (вказує `client_id`, перелік `product_ids` та суму `amount`).
2. **Перевірка автентифікації:** Система перевіряє, чи автентифікований менеджер (сценарій S5 із Lab 2/3). Якщо ні — перенаправляє на сторінку входу й завершує процес.
3. **Паралельна перевірка (fork/join):** Система одночасно запускає дві гілки:
   - перевірка існування клієнта в базі (`ClientRepository.findById`);
   - перевірка наявності обраних товарів (`ProductRepository.findByIds`).
4. **Перевірка результатів валідації даних:** Якщо клієнта не знайдено (S2) або список товарів порожній (S3) — система повертає відповідну помилку менеджеру і процес завершується.
5. **Перевірка суми угоди:** Система перевіряє умову `amount > 0` (S4). Якщо сума менша або дорівнює нулю — повертає помилку «Некоректна сума» і процес завершується.
6. **Надсилання повідомлення клієнту:** Система формує та надсилає клієнту повідомлення «Підтвердьте умови угоди».
7. **Очікування та обробка відповіді клієнта:**
   - **Клієнт підтвердив:** Система створює запис угоди зі статусом `new` (S1), повертає менеджеру підтвердження зі згенерованим `deal_id`, процес успішно завершується.
   - **Клієнт відхилив:** Система фіксує відмову (статус `rejected`), повідомляє менеджера про відхилення, процес завершується.
   - **Клієнт не відповів (таймаут 3 дні):** Система не блокує процес назавжди — після спливу таймера угода зберігається як чернетка (`draft`), менеджер отримує сповіщення про очікування, процес штатно завершується.

## 5. Розгалуження, паралельність та повідомлення

- **Умовні розгалуження (if/else):**
  1. Чи автентифікований менеджер? (так / ні)
  2. Чи існує клієнт? (так / ні)
  3. Чи обрано товари? (так / ні)
  4. Чи сума угоди > 0? (так / ні)
  5. Яка реакція клієнта на повідомлення? (підтверджено / відхилено / таймаут 3 дні)
- **Паралельна гілка (fork/join):** одночасне виконання перевірки клієнта та перевірки товарів після успішної автентифікації.
- **Повідомлення:**
  - *Хто надсилає:* Система (CRM).
  - *Хто приймає:* Клієнт.
  - *Зміст:* «Підтвердьте умови угоди».
  - *Що відбувається далі:* при підтвердженні створюється угода (`new`), при відмові — скасовується (`rejected`), при відсутності відповіді протягом 3 днів — процес продовжується без подальшого очікування і зберігає чернетку (`draft`).

## 6. Критерії прийняття

1. Артефакти: декларативний опис у `model/activity-diagram.mmd` та рендер у `model/activity-diagram.png`.
2. Використано рівно одну нотацію (Activity-діаграма з доріжками ролей Менеджер, Система, Клієнт).
3. Усі стани й дії досяжні, кожна гілка має чіткий перехід до кінцевого вузла (немає «дір» чи висячих вузлів).
4. Присутні щонайменше одне розгалуження, одна паралельна гілка (`fork/join`) та одне надсилання повідомлення між учасниками.
5. Для повідомлення клієнту обов'язково моделюються всі три гілки реакції: підтвердження (`new`), відмова (`rejected`) та відсутність відповіді протягом 3 днів (подія таймауту з переходом у статус `draft` без блокування процесу).6. Перед запуском паралельної перевірки (`fork`) обов'язково виконується перевірка автентифікації менеджера (`AuthCond`) з перенаправленням на `/login` у разі відмови (узгодження зі сценарієм S5 із Lab 2 та Lab 3).7. Кожна паралельна гілка валідації перевіряє свою умову окремо (`Клієнт існує?` та `Товари є?`) і повертає власне повідомлення про помилку («Клієнта не знайдено» за S2 або «Товари не обрано» за S3); у вузол `Join` сходяться лише успішні гілки.
> ```

**Відповідь AI (оновлена модель):**

```mermaid
flowchart TD
classDef startEnd fill:#d4edda,stroke:#28a745,stroke-width:2px,color:#155724;
classDef failEnd fill:#f8d7da,stroke:#dc3545,stroke-width:2px,color:#721c24;
classDef action fill:#e3f2fd,stroke:#1976d2,stroke-width:2px,color:#0d47a1;
classDef decision fill:#fff3cd,stroke:#ffc107,stroke-width:2px,color:#856404;
classDef sync fill:#e0e0e0,stroke:#616161,stroke-width:3px,color:#212121;
classDef message fill:#f3e5f5,stroke:#8e24aa,stroke-width:2px,color:#4a148c;

subgraph ManagerLane ["Роль: Менеджер"]
    StartNode([Початок]):::startEnd
    SubmitDeal["Подати заявку на створення угоди<br/>(клієнт, товари, сума)"]:::action
    RedirectLogin["Перенаправлення на сторінку входу<br/>(302 Redirect /login)"]:::failEnd
    ShowClientError["Отримати помилку:<br/>Клієнта не знайдено"]:::failEnd
    ShowProductsError["Отримати помилку:<br/>Товари не обрано"]:::failEnd
    ShowAmountError["Отримати помилку:<br/>Некоректна сума"]:::failEnd
    ManagerSuccess["Отримати підтвердження:<br/>Угода створена (201 Created)"]:::startEnd
    ManagerReject["Отримати сповіщення:<br/>Клієнт відхилив угоду"]:::failEnd
    ManagerTimeout["Отримати сповіщення:<br/>Таймаут, збережено як чернетку"]:::action
    EndFail([Кінець: Відмова]):::failEnd
    EndSuccess([Кінець: Угода створена]):::startEnd
    EndReject([Кінець: Відхилено]):::failEnd
    EndDraft([Кінець: Чернетка]):::startEnd
end

subgraph SystemLane ["Роль: Система (CRM)"]
    AuthCond{"Менеджер автентифікований?"}:::decision
    ForkSync{{"=== Fork: Паралельна перевірка ==="}}:::sync
    CheckClient["Перевірити існування клієнта<br/>(ClientRepository.findById)"]:::action
    CheckProducts["Перевірити наявність товарів<br/>(ProductRepository.findByIds)"]:::action
    ClientCond{"Клієнт існує?"}:::decision
    ProductsCond{"Товари є?"}:::decision
    JoinSync{{"=== Join: Синхронізація перевірок ==="}}:::sync
    CheckAmount{"Сума > 0?"}:::decision
    SendMessage["Надіслати повідомлення клієнту:<br/>Підтвердьте умови угоди"]:::message
    HandleResponse{"Обробка відповіді / таймауту"}:::decision
    CreateDealRecord["Створити угоду зі статусом 'new'<br/>(INSERT deal)"]:::action
    SetRejectedStatus["Встановити статус 'rejected'"]:::action
    SetDraftStatus["Зберегти як 'draft'<br/>(продовження без очікування)"]:::action
end

subgraph ClientLane ["Роль: Клієнт"]
    ReceiveInvite["Отримати повідомлення:<br/>Підтвердьте умови угоди"]:::message
    ClientDecision{"Рішення клієнта"}:::decision
    SendAccept["Надіслати відповідь:<br/>Підтверджено"]:::message
    SendDecline["Надіслати відповідь:<br/>Відхилено"]:::message
    TimeoutEvent["Немає відповіді<br/>(таймаут 3 дні)"]:::action
end

StartNode --> SubmitDeal
SubmitDeal --> AuthCond
AuthCond -- "Ні" --> RedirectLogin
RedirectLogin --> EndFail
AuthCond -- "Так" --> ForkSync

ForkSync --> CheckClient
ForkSync --> CheckProducts

CheckClient --> ClientCond
ClientCond -- "Ні" --> ShowClientError
ShowClientError --> EndFail
ClientCond -- "Так" --> JoinSync

CheckProducts --> ProductsCond
ProductsCond -- "Ні" --> ShowProductsError
ShowProductsError --> EndFail
ProductsCond -- "Так" --> JoinSync

JoinSync --> CheckAmount
CheckAmount -- "Ні (<= 0)" --> ShowAmountError
ShowAmountError --> EndFail
CheckAmount -- "Так (> 0)" --> SendMessage

SendMessage -.->|"Повідомлення"| ReceiveInvite
ReceiveInvite --> ClientDecision
ClientDecision -- "Підтвердити" --> SendAccept
ClientDecision -- "Відхилити" --> SendDecline
ClientDecision -- "Мовчання 3 дні" --> TimeoutEvent

SendAccept -.->|"Відповідь: Так"| HandleResponse
SendDecline -.->|"Відповідь: Ні"| HandleResponse
TimeoutEvent -.->|"Подія таймауту"| HandleResponse

HandleResponse -- "Підтверджено" --> CreateDealRecord
CreateDealRecord --> ManagerSuccess
ManagerSuccess --> EndSuccess

HandleResponse -- "Відхилено" --> SetRejectedStatus
SetRejectedStatus --> ManagerReject
ManagerReject --> EndReject

HandleResponse -- "Таймаут 3 дні" --> SetDraftStatus
SetDraftStatus --> ManagerTimeout
ManagerTimeout --> EndDraft
```


---

## Повторна генерація після оновлення spec.md (подія часу в Системі, send signal / accept event)

**Промпт:**

> За оновленим `spec.md` (коміт `1b58098`) онови Mermaid Activity-діаграму `model/activity-diagram.mmd`:
> 1. Перенеси таймаут 3 дні з доріжки Клієнта в доріжку `SystemLane` як подію часу (`@{ shape: hourglass }`) після очікування події клієнта.
> 2. Познач надсилання сигналів (`SendMessage`, `SendAccept`, `SendDecline`) формою `@{ shape: flag }` з позначкою `«send signal»`.
> 3. Познач прийом подій (`ReceiveInvite`, `AcceptReply`) увігнутою формою `>"«accept event»..."]`.
> 4. Залиш у `ClientLane` лише реальні дії клієнта («Підтвердити» і «Відхилити»).

**Відповідь AI (оновлена модель):**

```mermaid
flowchart TD
classDef startEnd fill:#d4edda,stroke:#28a745,stroke-width:2px,color:#155724;
classDef failEnd fill:#f8d7da,stroke:#dc3545,stroke-width:2px,color:#721c24;
classDef action fill:#e3f2fd,stroke:#1976d2,stroke-width:2px,color:#0d47a1;
classDef decision fill:#fff3cd,stroke:#ffc107,stroke-width:2px,color:#856404;
classDef sync fill:#e0e0e0,stroke:#616161,stroke-width:3px,color:#212121;
classDef message fill:#f3e5f5,stroke:#8e24aa,stroke-width:2px,color:#4a148c;
classDef timer fill:#fff8e1,stroke:#f57c00,stroke-width:2px,color:#e65100;

subgraph ManagerLane ["Роль: Менеджер"]
    StartNode([Початок]):::startEnd
    SubmitDeal["Подати заявку на створення угоди<br/>(клієнт, товари, сума)"]:::action
    RedirectLogin["Перенаправлення на сторінку входу<br/>(302 Redirect /login)"]:::failEnd
    ShowClientError["Отримати помилку:<br/>Клієнта не знайдено"]:::failEnd
    ShowProductsError["Отримати помилку:<br/>Товари не обрано"]:::failEnd
    ShowAmountError["Отримати помилку:<br/>Некоректна сума"]:::failEnd
    ManagerSuccess["Отримати підтвердження:<br/>Угода створена (201 Created)"]:::startEnd
    ManagerReject["Отримати сповіщення:<br/>Клієнт відхилив угоду"]:::failEnd
    ManagerTimeout["Отримати сповіщення:<br/>Таймаут, збережено як чернетку"]:::action
    EndFail([Кінець: Відмова]):::failEnd
    EndSuccess([Кінець: Угода створена]):::startEnd
    EndReject([Кінець: Відхилено]):::failEnd
    EndDraft([Кінець: Чернетка]):::startEnd
end

subgraph SystemLane ["Роль: Система (CRM)"]
    AuthCond{"Менеджер автентифікований?"}:::decision
    ForkSync{{"=== Fork: Паралельна перевірка ==="}}:::sync
    CheckClient["Перевірити існування клієнта<br/>(ClientRepository.findById)"]:::action
    CheckProducts["Перевірити наявність товарів<br/>(ProductRepository.findByIds)"]:::action
    ClientCond{"Клієнт існує?"}:::decision
    ProductsCond{"Товари є?"}:::decision
    JoinSync{{"=== Join: Синхронізація перевірок ==="}}:::sync
    CheckAmount{"Сума > 0?"}:::decision
    SendMessage@{ shape: flag, label: "«send signal»<br/>Надіслати повідомлення клієнту:<br/>Підтвердьте умови угоди" }
    WaitResponse{"Очікування події<br/>(до 3 днів)"}:::decision
    AcceptReply>"«accept event»<br/>Прийом відповіді клієнта"]:::message
    TimeoutTimer@{ shape: hourglass }
    HandleResponse{"Відповідь клієнта"}:::decision
    CreateDealRecord["Створити угоду зі статусом 'new'<br/>(INSERT deal)"]:::action
    SetRejectedStatus["Встановити статус 'rejected'"]:::action
    SetDraftStatus["Зберегти як 'draft'<br/>(продовження без очікування)"]:::action
end

subgraph ClientLane ["Роль: Клієнт"]
    ReceiveInvite>"«accept event»<br/>Отримати повідомлення:<br/>Підтвердьте умови угоди"]:::message
    ClientDecision{"Рішення клієнта"}:::decision
    SendAccept@{ shape: flag, label: "«send signal»<br/>Надіслати відповідь:<br/>Підтверджено" }
    SendDecline@{ shape: flag, label: "«send signal»<br/>Надіслати відповідь:<br/>Відхилено" }
end

class SendMessage,SendAccept,SendDecline message
class TimeoutTimer timer

StartNode --> SubmitDeal
SubmitDeal --> AuthCond
AuthCond -- "Ні" --> RedirectLogin
RedirectLogin --> EndFail
AuthCond -- "Так" --> ForkSync

ForkSync --> CheckClient
ForkSync --> CheckProducts

CheckClient --> ClientCond
ClientCond -- "Ні" --> ShowClientError
ShowClientError --> EndFail
ClientCond -- "Так" --> JoinSync

CheckProducts --> ProductsCond
ProductsCond -- "Ні" --> ShowProductsError
ShowProductsError --> EndFail
ProductsCond -- "Так" --> JoinSync

JoinSync --> CheckAmount
CheckAmount -- "Ні (<= 0)" --> ShowAmountError
ShowAmountError --> EndFail
CheckAmount -- "Так (> 0)" --> SendMessage

SendMessage -.->|"Повідомлення"| ReceiveInvite
SendMessage --> WaitResponse

ReceiveInvite --> ClientDecision
ClientDecision -- "Підтвердити" --> SendAccept
ClientDecision -- "Відхилити" --> SendDecline

SendAccept -.->|"Сигнал: Так"| AcceptReply
SendDecline -.->|"Сигнал: Ні"| AcceptReply

WaitResponse -- "Надійшла відповідь" --> AcceptReply
WaitResponse -- "Немає відповіді" --> TimeoutTimer

AcceptReply --> HandleResponse
HandleResponse -- "Підтверджено" --> CreateDealRecord
CreateDealRecord --> ManagerSuccess
ManagerSuccess --> EndSuccess

HandleResponse -- "Відхилено" --> SetRejectedStatus
SetRejectedStatus --> ManagerReject
ManagerReject --> EndReject

TimeoutTimer -- "Таймаут 3 дні (подія часу)" --> SetDraftStatus
SetDraftStatus --> ManagerTimeout
ManagerTimeout --> EndDraft
```


---

## Повторна генерація після виправлення життєвого циклу draft та конкуруючих подій (коміти `5491b2c` і `c00244a`)

**Промпт:**

> Онови Mermaid Activity-діаграму `model/activity-diagram.mmd` за оновленою специфікацією `spec.md` (`5491b2c`, `c00244a`):
> 1. Одразу після `Сума > 0` (`Так`) додай створення чернетки угоди в БД зі статусом `'draft'` (`INSERT deal`).
> 2. Прибери умовний ромб `WaitResponse`: після `SendMessage` (`«send signal»`) потік у доріжці Системи має переходити на дві конкуруючі події — `AcceptReply` (`«accept event» Прийом відповіді клієнта`) та `TimeoutTimer` (`@{ shape: hourglass }`, таймер 3 дні, що скасовує очікування).
> 3. За результатами оновлюй статус чернетки (`UPDATE deal` на `'new'` або `'rejected'`) або залишай `'draft'` без створення нового запису після підтвердження/відхилення.
> 4. Прибери `201 Created` із фіналу менеджера: усі три фінальні сповіщення менеджеру оформи як сигнали (`«send signal»` у доріжці Системи → `«accept event»` у доріжці Менеджера).

**Відповідь AI (оновлена модель):**

```mermaid
flowchart TD
classDef startEnd fill:#d4edda,stroke:#28a745,stroke-width:2px,color:#155724;
classDef failEnd fill:#f8d7da,stroke:#dc3545,stroke-width:2px,color:#721c24;
classDef action fill:#e3f2fd,stroke:#1976d2,stroke-width:2px,color:#0d47a1;
classDef decision fill:#fff3cd,stroke:#ffc107,stroke-width:2px,color:#856404;
classDef sync fill:#e0e0e0,stroke:#616161,stroke-width:3px,color:#212121;
classDef message fill:#f3e5f5,stroke:#8e24aa,stroke-width:2px,color:#4a148c;
classDef timer fill:#fff8e1,stroke:#f57c00,stroke-width:2px,color:#e65100;

subgraph ManagerLane ["Роль: Менеджер"]
    StartNode([Початок]):::startEnd
    SubmitDeal["Подати заявку на створення угоди<br/>(клієнт, товари, сума)"]:::action
    RedirectLogin["Перенаправлення на сторінку входу<br/>(302 Redirect /login)"]:::failEnd
    ShowClientError["Отримати помилку:<br/>Клієнта не знайдено"]:::failEnd
    ShowProductsError["Отримати помилку:<br/>Товари не обрано"]:::failEnd
    ShowAmountError["Отримати помилку:<br/>Некоректна сума"]:::failEnd
    AcceptSuccess>"«accept event»<br/>Отримати сповіщення:<br/>Угоду підтверджено (new)"]:::message
    AcceptReject>"«accept event»<br/>Отримати сповіщення:<br/>Клієнт відхилив (rejected)"]:::message
    AcceptTimeout>"«accept event»<br/>Отримати сповіщення:<br/>Таймаут, збережено як draft"]:::message
    EndFail([Кінець: Відмова]):::failEnd
    EndSuccess([Кінець: Угода створена]):::startEnd
    EndReject([Кінець: Відхилено]):::failEnd
    EndDraft([Кінець: Чернетка]):::startEnd
end

subgraph SystemLane ["Роль: Система (CRM)"]
    AuthCond{"Менеджер автентифікований?"}:::decision
    ForkSync{{"=== Fork: Паралельна перевірка ==="}}:::sync
    CheckClient["Перевірити існування клієнта<br/>(ClientRepository.findById)"]:::action
    CheckProducts["Перевірити наявність товарів<br/>(ProductRepository.findByIds)"]:::action
    ClientCond{"Клієнт існує?"}:::decision
    ProductsCond{"Товари є?"}:::decision
    JoinSync{{"=== Join: Синхронізація перевірок ==="}}:::sync
    CheckAmount{"Сума > 0?"}:::decision
    CreateDraftDeal["Створити чернетку угоди 'draft'<br/>(INSERT deal)"]:::action
    SendMessage@{ shape: flag, label: "«send signal»<br/>Надіслати повідомлення клієнту:<br/>Підтвердьте умови угоди" }
    AcceptReply>"«accept event»<br/>Прийом відповіді клієнта"]:::message
    TimeoutTimer@{ shape: hourglass }
    HandleResponse{"Відповідь клієнта"}:::decision
    UpdateNewStatus["Оновити статус на 'new'<br/>(UPDATE deal)"]:::action
    UpdateRejectedStatus["Оновити статус на 'rejected'<br/>(UPDATE deal)"]:::action
    KeepDraftStatus["Залишити статус 'draft'<br/>(продовження без очікування)"]:::action
    NotifySuccess@{ shape: flag, label: "«send signal»<br/>Надіслати сповіщення менеджеру:<br/>Угоду підтверджено" }
    NotifyReject@{ shape: flag, label: "«send signal»<br/>Надіслати сповіщення менеджеру:<br/>Клієнт відхилив" }
    NotifyTimeout@{ shape: flag, label: "«send signal»<br/>Надіслати сповіщення менеджеру:<br/>Таймаут 3 дні (draft)" }
end

subgraph ClientLane ["Роль: Клієнт"]
    ReceiveInvite>"«accept event»<br/>Отримати повідомлення:<br/>Підтвердьте умови угоди"]:::message
    ClientDecision{"Рішення клієнта"}:::decision
    SendAccept@{ shape: flag, label: "«send signal»<br/>Надіслати відповідь:<br/>Підтверджено" }
    SendDecline@{ shape: flag, label: "«send signal»<br/>Надіслати відповідь:<br/>Відхилено" }
end

class SendMessage,SendAccept,SendDecline,NotifySuccess,NotifyReject,NotifyTimeout message
class TimeoutTimer timer

StartNode --> SubmitDeal
SubmitDeal --> AuthCond
AuthCond -- "Ні" --> RedirectLogin
RedirectLogin --> EndFail
AuthCond -- "Так" --> ForkSync

ForkSync --> CheckClient
ForkSync --> CheckProducts

CheckClient --> ClientCond
ClientCond -- "Ні" --> ShowClientError
ShowClientError --> EndFail
ClientCond -- "Так" --> JoinSync

CheckProducts --> ProductsCond
ProductsCond -- "Ні" --> ShowProductsError
ShowProductsError --> EndFail
ProductsCond -- "Так" --> JoinSync

JoinSync --> CheckAmount
CheckAmount -- "Ні (<= 0)" --> ShowAmountError
ShowAmountError --> EndFail
CheckAmount -- "Так (> 0)" --> CreateDraftDeal

CreateDraftDeal --> SendMessage
SendMessage -.->|"Повідомлення"| ReceiveInvite
SendMessage -->|"Очікування відповіді"| AcceptReply
SendMessage -->|"Запуск таймера (скасовує очікування)"| TimeoutTimer

ReceiveInvite --> ClientDecision
ClientDecision -- "Підтвердити" --> SendAccept
ClientDecision -- "Відхилити" --> SendDecline

SendAccept -.->|"Сигнал: Так"| AcceptReply
SendDecline -.->|"Сигнал: Ні"| AcceptReply

AcceptReply --> HandleResponse
HandleResponse -- "Підтверджено" --> UpdateNewStatus
UpdateNewStatus --> NotifySuccess
NotifySuccess -.->|"Сповіщення: new"| AcceptSuccess
AcceptSuccess --> EndSuccess

HandleResponse -- "Відхилено" --> UpdateRejectedStatus
UpdateRejectedStatus --> NotifyReject
NotifyReject -.->|"Сповіщення: rejected"| AcceptReject
AcceptReject --> EndReject

TimeoutTimer -- "Таймаут 3 дні (подія часу;<br/>скасовує очікування відповіді)" --> KeepDraftStatus
KeepDraftStatus --> NotifyTimeout
NotifyTimeout -.->|"Сповіщення: draft"| AcceptTimeout
AcceptTimeout --> EndDraft
```


---

## Уточнення перериваної області та скасування таймера (за `spec.md` після `ai/prompt-4.md`)

**Промпт:**

> За оновленим критерієм 7 у `spec.md` об'єднай вузли `AcceptReply` та `TimeoutTimer` у спільну переривану область `subgraph InterruptRegion ["Переривана область: перша подія скасовує іншу"]` у межах `SystemLane` та додай підпис `"Скасовує таймер"` на переході `AcceptReply --> HandleResponse`.

**Відповідь AI (фінальний фрагмент змін у `SystemLane`):**

```mermaid
    subgraph InterruptRegion ["Переривана область: перша подія скасовує іншу"]
        AcceptReply>"«accept event»<br/>Прийом відповіді клієнта"]:::message
        TimeoutTimer@{ shape: hourglass }
    end
...
AcceptReply -- "Скасовує таймер" --> HandleResponse
```


---

## Повний код діаграми після додавання `InterruptRegion` (без скорочень, коміт `e47dbe8`)

```mermaid
flowchart TD
classDef startEnd fill:#d4edda,stroke:#28a745,stroke-width:2px,color:#155724;
classDef failEnd fill:#f8d7da,stroke:#dc3545,stroke-width:2px,color:#721c24;
classDef action fill:#e3f2fd,stroke:#1976d2,stroke-width:2px,color:#0d47a1;
classDef decision fill:#fff3cd,stroke:#ffc107,stroke-width:2px,color:#856404;
classDef sync fill:#e0e0e0,stroke:#616161,stroke-width:3px,color:#212121;
classDef message fill:#f3e5f5,stroke:#8e24aa,stroke-width:2px,color:#4a148c;
classDef timer fill:#fff8e1,stroke:#f57c00,stroke-width:2px,color:#e65100;

subgraph ManagerLane ["Роль: Менеджер"]
    StartNode([Початок]):::startEnd
    SubmitDeal["Подати заявку на створення угоди<br/>(клієнт, товари, сума)"]:::action
    RedirectLogin["Перенаправлення на сторінку входу<br/>(302 Redirect /login)"]:::failEnd
    ShowClientError["Отримати помилку:<br/>Клієнта не знайдено"]:::failEnd
    ShowProductsError["Отримати помилку:<br/>Товари не обрано"]:::failEnd
    ShowAmountError["Отримати помилку:<br/>Некоректна сума"]:::failEnd
    AcceptSuccess>"«accept event»<br/>Отримати сповіщення:<br/>Угоду підтверджено (new)"]:::message
    AcceptReject>"«accept event»<br/>Отримати сповіщення:<br/>Клієнт відхилив (rejected)"]:::message
    AcceptTimeout>"«accept event»<br/>Отримати сповіщення:<br/>Таймаут, збережено як draft"]:::message
    EndFail([Кінець: Відмова]):::failEnd
    EndSuccess([Кінець: Угода створена]):::startEnd
    EndReject([Кінець: Відхилено]):::failEnd
    EndDraft([Кінець: Чернетка]):::startEnd
end

subgraph SystemLane ["Роль: Система (CRM)"]
    AuthCond{"Менеджер автентифікований?"}:::decision
    ForkSync{{"=== Fork: Паралельна перевірка ==="}}:::sync
    CheckClient["Перевірити існування клієнта<br/>(ClientRepository.findById)"]:::action
    CheckProducts["Перевірити наявність товарів<br/>(ProductRepository.findByIds)"]:::action
    ClientCond{"Клієнт існує?"}:::decision
    ProductsCond{"Товари є?"}:::decision
    JoinSync{{"=== Join: Синхронізація перевірок ==="}}:::sync
    CheckAmount{"Сума > 0?"}:::decision
    CreateDraftDeal["Створити чернетку угоди 'draft'<br/>(INSERT deal)"]:::action
    SendMessage@{ shape: flag, label: "«send signal»<br/>Надіслати повідомлення клієнту:<br/>Підтвердьте умови угоди" }
    subgraph InterruptRegion ["Переривана область: перша подія скасовує іншу"]
        AcceptReply>"«accept event»<br/>Прийом відповіді клієнта"]:::message
        TimeoutTimer@{ shape: hourglass }
    end
    HandleResponse{"Відповідь клієнта"}:::decision
    UpdateNewStatus["Оновити статус на 'new'<br/>(UPDATE deal)"]:::action
    UpdateRejectedStatus["Оновити статус на 'rejected'<br/>(UPDATE deal)"]:::action
    KeepDraftStatus["Залишити статус 'draft'<br/>(продовження без очікування)"]:::action
    NotifySuccess@{ shape: flag, label: "«send signal»<br/>Надіслати сповіщення менеджеру:<br/>Угоду підтверджено" }
    NotifyReject@{ shape: flag, label: "«send signal»<br/>Надіслати сповіщення менеджеру:<br/>Клієнт відхилив" }
    NotifyTimeout@{ shape: flag, label: "«send signal»<br/>Надіслати сповіщення менеджеру:<br/>Таймаут 3 дні (draft)" }
end

subgraph ClientLane ["Роль: Клієнт"]
    ReceiveInvite>"«accept event»<br/>Отримати повідомлення:<br/>Підтвердьте умови угоди"]:::message
    ClientDecision{"Рішення клієнта"}:::decision
    SendAccept@{ shape: flag, label: "«send signal»<br/>Надіслати відповідь:<br/>Підтверджено" }
    SendDecline@{ shape: flag, label: "«send signal»<br/>Надіслати відповідь:<br/>Відхилено" }
end

class SendMessage,SendAccept,SendDecline,NotifySuccess,NotifyReject,NotifyTimeout message
class TimeoutTimer timer
style InterruptRegion stroke-dasharray: 5 5,stroke:#8e24aa,fill:#faf5ff

StartNode --> SubmitDeal
SubmitDeal --> AuthCond
AuthCond -- "Ні" --> RedirectLogin
RedirectLogin --> EndFail
AuthCond -- "Так" --> ForkSync

ForkSync --> CheckClient
ForkSync --> CheckProducts

CheckClient --> ClientCond
ClientCond -- "Ні" --> ShowClientError
ShowClientError --> EndFail
ClientCond -- "Так" --> JoinSync

CheckProducts --> ProductsCond
ProductsCond -- "Ні" --> ShowProductsError
ShowProductsError --> EndFail
ProductsCond -- "Так" --> JoinSync

JoinSync --> CheckAmount
CheckAmount -- "Ні (<= 0)" --> ShowAmountError
ShowAmountError --> EndFail
CheckAmount -- "Так (> 0)" --> CreateDraftDeal

CreateDraftDeal --> SendMessage
SendMessage -.->|"Повідомлення"| ReceiveInvite
SendMessage -->|"Очікування відповіді"| AcceptReply
SendMessage -->|"Запуск таймера 3 дні"| TimeoutTimer

ReceiveInvite --> ClientDecision
ClientDecision -- "Підтвердити" --> SendAccept
ClientDecision -- "Відхилити" --> SendDecline

SendAccept -.->|"Сигнал: Так"| AcceptReply
SendDecline -.->|"Сигнал: Ні"| AcceptReply

AcceptReply -- "Скасовує таймер" --> HandleResponse
HandleResponse -- "Підтверджено" --> UpdateNewStatus
UpdateNewStatus --> NotifySuccess
NotifySuccess -.->|"Сповіщення: new"| AcceptSuccess
AcceptSuccess --> EndSuccess

HandleResponse -- "Відхилено" --> UpdateRejectedStatus
UpdateRejectedStatus --> NotifyReject
NotifyReject -.->|"Сповіщення: rejected"| AcceptReject
AcceptReject --> EndReject

TimeoutTimer -- "Таймаут 3 дні (подія часу;<br/>скасовує очікування відповіді)" --> KeepDraftStatus
KeepDraftStatus --> NotifyTimeout
NotifyTimeout -.->|"Сповіщення: draft"| AcceptTimeout
AcceptTimeout --> EndDraft
```
