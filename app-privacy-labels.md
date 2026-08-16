# App Privacy Labels — Placy AR (App Store Connect)

Внутренний документ, **не публикуется**. Шпаргалка для заполнения секции **App Privacy** в App Store Connect.

Должен оставаться синхронным с `placy-privacy-policy-apple.md` — если в политику добавляются/убираются категории данных, обновить и здесь, и в App Store Connect.

## Чек-лист перед публикацией обновлённой политики

- [ ] Bumped «Effective date» и «Last updated» в шапке `placy-privacy-policy-apple.md`.
- [ ] Юр. имя в Section 1 политики совпадает с тем, что в Apple Developer account / App Store Connect (на 2026-05: **Vasilii Kotov**). Если в App Store Connect используется другое легальное написание — использовать его.
- [ ] App Privacy labels в App Store Connect соответствуют таблице ниже.
- [ ] Public URL политики приватности обновлён (хостинг + ссылка в App Store Connect).

## Ожидаемые App Privacy labels

| Category | Type | Linked to user? | Used for tracking? | Источник в политике |
|----------|------|-----------------|--------------------|---------------------|
| **Identifiers** | User ID | Yes | No | Section 2.1 — backend account ID; 2.6 — Firebase installation ID |
| **Contact Info** | Email Address | Yes | No | Section 2.1 — Sign in with Apple (может быть private relay) |
| **User Content** | Photos or Videos | Yes | No | Section 2.2 — фото для генерации 3D-модели |
| **User Content** | Other User Content | Yes | No | Section 2.2 — пользовательские имена объектов |
| **Purchases** | Purchase History | Yes | No | Section 2.5 — IAP records (transaction id, product id, credited amount) |
| **Usage Data** | Product Interaction | Yes | No | Section 2.6 — Firebase Analytics (screen views, feature interactions, generation events) |
| **Diagnostics** | Crash Data | No | No | Section 2.7 — opt-in через Apple «Share with App Developers» |
| **Diagnostics** | Performance Data | No | No | Section 2.7 — opt-in через Apple «Share with App Developers» |

## Важные «No» галочки

- **Tracking** — нет ни по одной категории. Мы не используем рекламные SDK и не делаем cross-context behavioral advertising (Section 7 политики).
- **Sale of personal data** — нет. Прямо заявлено в Section 2 и 7.
- **ML training on user content** — нет. Прямо заявлено в Section 2 («we do not use your uploaded content to train machine-learning models»).
- **Location** — не собирается ни в каком виде.
- **Health & Fitness, Financial Info, Sensitive Info, Contacts, Browsing History, Search History** — не собирается.

## Sub-processors (для Apple data privacy questionnaire)

| Третья сторона | Категория данных | Цель |
|----------------|------------------|------|
| Apple | Authentication payload, signed IAP transaction, APNs token, crash/performance reports | Sign in with Apple, StoreKit, push delivery, диагностика |
| Google (Firebase) | FCM token, analytics events, device/app metadata, installation ID | Push routing (FCM), usage analytics |
| Cloud ML inference provider | Загруженное изображение + opaque generation id | Генерация 3D-модели |

Подробности — Section 5 политики.
