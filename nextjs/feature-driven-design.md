feature driven design / feature based architecture / self contained feature

```
├── features/                          # 🔥 Основная директория фич
│   ├── auth/                          # Фича: аутентификация
│   │   ├── components/
│   │   │   ├── login-form.tsx
│   │   │   └── logout-button.tsx
│   │   ├── hooks/
│   │   │   ├── use-login.ts
│   │   │   └── use-session.ts
│   │   ├── api/
│   │   │   └── auth-client.ts        # клиентские вызовы API
│   │   ├── schemas/
│   │   │   └── auth.schema.ts
│   │   ├── types/
│   │   │   └── auth.types.ts
│   │   ├── store/                     # если используете Zustand
│   │   │   └── auth-store.ts
│   │   └── index.ts                   # публичное API фичи
│   │
│   ├── dashboard/                     # Фича: дашборд (общая логика)
│   │   ├── components/
│   │   │   ├── stats-card.tsx
│   │   │   └── recent-activity.tsx
│   │   ├── hooks/
│   │   ├── api/
│   │   └── index.ts
│   │
│   ├── user-dashboard/                # Фича: юзер-дашборд
│   │   ├── components/
│   │   ├── hooks/
│   │   └── index.ts
│   │
│   ├── admin-dashboard/               # Фича: админ-дашборд
│   │   ├── components/
│   │   │   ├── admin-stats.tsx
│   │   │   └── user-management.tsx
│   │   ├── hooks/
│   │   ├── api/
│   │   └── index.ts
│   │
│   ├── i18n/                          # Фича: интернационализация
│   │   ├── components/
│   │   │   └── language-switcher.tsx
│   │   ├── hooks/
│   │   │   ├── use-translations.ts
│   │   │   └── use-language.ts
│   │   ├── lib/
│   │   │   ├── get-translations.ts
│   │   │   └── language-context.tsx
<!-- │   │   ├── locales/                   # переместить сюда из корня -->
<!-- │   │   │   ├── en.json -->
<!-- │   │   │   └── ru.json -->
│   │   └── index.ts
│   │
│   ├── theme/                         # Фича: темизация
│   │   ├── components/
│   │   │   ├── theme-toggle.tsx
│   │   │   └── theme-provider.tsx
│   │   ├── hooks/
│   │   │   └── use-theme.ts
│   │   └── index.ts
│   │
│   └── notifications/                 # Фича: уведомления (toast)
│       ├── components/
│       │   └── toast.tsx
│       ├── hooks/
│       │   └── use-toast.ts
│       └── index.ts
│
├── shared/                            # 🧩 Переиспользуемый код (бывший src/shared)
│   ├── ui/                            # UI-кирпичики (shadcn/mantine)
│   │   ├── button.tsx
│   │   ├── card.tsx
│   │   ├── input.tsx
│   │   ├── sheet.tsx
│   │   └── tooltip.tsx
│   │
│   ├── components/                    # Универсальные компоненты
│   │   ├── logo.tsx
│   │   ├── text-link.tsx
│   │   └── loading-screen.tsx
│   │
│   ├── layout/                        # Глобальные лейауты
│   │   ├── client-layout.tsx
│   │   ├── header.tsx
│   │   └── sidebar.tsx
│   │
│   ├── hooks/                         # Универсальные хуки
│   │   └── use-mobile.ts
│   │
│   ├── lib/                           # Утилиты и конфиги
│   │   ├── env.ts
│   │   ├── utils.ts
│   │   ├── schemas.ts                 # общие схемы
│   │   └── config/
│   │       ├── site.ts
│   │       └── app-main-meta-data.json
│   │
│   ├── icons/                         # Иконки
│   │   └── loader-icon.tsx
│   │
│   └── types/                         # Глобальные типы
│       └── common.types.ts
│
├── app/                               # 📁 Next.js App Router (остаётся, но упрощается)
│   ├── (public)/
│   │   ├── page.tsx                   # импортирует { HeroSection } из features/landing
│   │   └── about/
│   │       └── page.tsx
│   │
│   ├── (protected)/
│   │   ├── @admin/
│   │   │   └── dashboard/
│   │   │       └── page.tsx           # импортирует { AdminDashboard } из features/admin-dashboard
│   │   ├── @user/
│   │   │   └── dashboard/
│   │   │       └── page.tsx           # импортирует { UserDashboard } из features/user-dashboard
│   │   ├── unauthorized/
│   │   │   └── page.tsx
│   │   └── layout.tsx
│   │
│   ├── api/
│   │   ├── auth/[...nextauth]/
│   │   │   └── route.ts
│   │   └── health/
│   │       └── route.ts
│   │
│   ├── layout.tsx
│   ├── globals.css
│   ├── error.tsx
│   ├── not-found.tsx
│   ├── robots.ts
│   └── sitemap.ts
│
├── e2e/                               # остаётся без изменений
│   └── home.spec.ts
│
├── locales/                           # переводы
│
├── .github/                           # CI/CD без изменений
├── public/                            # статика
└── ... конфиги
```
