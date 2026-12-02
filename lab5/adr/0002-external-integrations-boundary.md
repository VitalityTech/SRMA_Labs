# ADR-0002: Межа системи (CRM System Boundary), порти та узгодження зовнішніх інтеграцій із Lab 2

## Status

Accepted

## Context and Problem Statement

У першій версії компонентної моделі CRM містила чотири зовнішні інтеграції: `Identity Provider` (OAuth2/OIDC), `Notification Gateway` (SMS/Email), `Payment Gateway` та `External ERP / Inventory API`. Аудит проти `lab2/spec.md` (розд. 4 «Поза обсягом») показав, що фінансові транзакції (`Payment Gateway`) та SMS/Email-розсилки (`Notification Gateway`) прямо винесені за обсяг, а перевірки залишків у зовнішній ERP (`External ERP`) у вимогах Lab 2 взагалі немає. Потрібно узгодити межу системи й зовнішні інтеграції з Lab 1–4.

## Considered Options

1. **Залишити зовні `CRM System Boundary` лише підтверджену вимогами інтеграцію `Identity Provider (OAuth2 / OIDC)` через порт (`portout`), а `Payment Gateway`, `Notification Gateway (SMS/Email)` і `External ERP` винести в «Поза обсягом» (за Lab 2).**
2. **Залишити всі чотири зовнішні шлюзи на діаграмі попри розділ Out of Scope у Lab 2.**

### Оцінка варіантів

#### Варіант 1: Лише підтверджені інтеграції через порти межі (обрано)
- **Плюси (+):**
  - Повна узгодженість із Lab 2 (Out of Scope) та Lab 4 (сповіщення клієнту й менеджеру йдуть у веб-кабінети через внутрішній `NotificationService` та події `«event»`, без SMS/Email).
  - Кожна зовнішня інтеграція на діаграмі (`Identity Provider`) має пряме трасування до вимог (`UC-1`, `FR-05`, `S5`, `NFR-03`).
  - Зовнішні з'єднання на межі `CRM System Boundary` явно оформлені UML-портами (`portin` / `portout`).
- **Мінуси (-):**
  - При додаванні онлайн-оплат чи SMS-розсилок у майбутніх релізах знадобиться оновити вимоги Lab 2 і додати відповідні порти в архітектуру.

#### Варіант 2: Залишити всі чотири зовнішні сервіси
- **Плюси (+):**
  - Показує потенційні майбутні інтеграції заздалегідь.
- **Мінуси (-):**
  - Прямо суперечить розділу Out of Scope у Lab 2 і створює нетрасовані залежності на діаграмі.

## Decision Outcome

Обрано варіант 1: **зовні `CRM System Boundary` через порт `OAuth2 / OIDC Port` підключено `Identity Provider (OAuth2 / OIDC)`; `Payment Gateway`, `Notification Gateway (SMS/Email)` і `External ERP` прибрані з моделі й зафіксовані в «Поза обсягом» у `spec.md`**.

### Positive Consequences

- Усі компоненти та зовнішня інтеграція на єдиній PlantUML-діаграмі (`model/component-diagram.puml`) мають повне трасування до Lab 1–4.
- Чітка межа відповідальності між CRM та зовнішнім провайдером автентифікації.

### Negative Consequences

- Зовнішній виклик `Identity Provider` через `OAuth2 / OIDC Port` вимагає шифрування TLS >= 1.2 згідно з NFR-03.
