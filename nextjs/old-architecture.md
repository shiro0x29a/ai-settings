.
├── e2e
│   └── home.spec.ts
├── .github
│   ├── ISSUE_TEMPLATE
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   ├── workflows
│   │   ├── check.yml
│   │   └── playwright.yml
│   └── nodejs.version
├── locales
│   ├── ar.json
│   ├── bn.json
│   ├── en.json
│   ├── es.json
│   ├── fr.json
│   └── zh.json
├── public
│   ├── favicon.ico
│   ├── logo.svg
│   ├── manifest.json
│   ├── og-image.webp
│   └── placeholder.svg
├── src
│   ├── app
│   │   ├── api
│   │   │   ├── auth
│   │   │   │   └── [...nextauth]
│   │   │   │       └── route.ts
│   │   │   └── health
│   │   │       └── route.ts
│   │   ├── auth
│   │   │   └── login
│   │   │       └── page.tsx
│   │   ├── (protected)
│   │   │   ├── @admin
│   │   │   │   ├── dashboard
│   │   │   │   │   └── page.tsx
│   │   │   │   └── default.tsx
│   │   │   ├── unauthorized
│   │   │   │   └── page.tsx
│   │   │   ├── @user
│   │   │   │   ├── dashboard
│   │   │   │   │   └── page.tsx
│   │   │   │   └── default.tsx
│   │   │   └── layout.tsx
│   │   ├── (public)
│   │   │   ├── about
│   │   │   │   └── page.tsx
│   │   │   └── page.tsx
│   │   ├── error.tsx
│   │   ├── globals.css
│   │   ├── layout.tsx
│   │   ├── manifest.ts
│   │   ├── not-found.tsx
│   │   ├── page.tsx
│   │   ├── robots.ts
│   │   └── sitemap.ts
│   └── shared
│       ├── components
│       │   ├── common
│       │   │   ├── head-manager.tsx
│       │   │   └── loading-screen.tsx
│       │   ├── icon
│       │   │   └── LoaderIcon.tsx
│       │   ├── hero-section.tsx
│       │   ├── language-switcher.tsx
│       │   ├── logo.tsx
│       │   ├── text-link.tsx
│       │   ├── theme-provider.tsx
│       │   └── theme-toggle.tsx
│       ├── hooks
│       │   ├── use-mobile.ts
│       │   └── use-toast.ts
│       ├── layout
│       │   ├── client-layout.tsx
│       │   ├── header.tsx
│       │   └── sidebar.tsx
│       ├── lib
│       │   ├── auth
│       │   │   ├── auth-context.tsx
│       │   │   ├── next-auth-options.ts
│       │   │   ├── session-provider.tsx
│       │   │   └── types.ts
│       │   ├── config
│       │   │   ├── app-main-meta-data.json
│       │   │   └── site.ts
│       │   ├── i18n
│       │   │   ├── get-translations.ts
│       │   │   ├── language-context.tsx
│       │   │   ├── types.ts
│       │   │   └── use-translations.ts
│       │   ├── env.ts
│       │   ├── schemas.ts
│       │   ├── utils.test.ts
│       │   └── utils.ts
│       └── ui
│           ├── button.test.tsx
│           ├── button.tsx
│           ├── card.test.tsx
│           ├── card.tsx
│           ├── dropdown-menu.tsx
│           ├── input-error.tsx
│           ├── input.tsx
│           ├── label.tsx
│           ├── password-input.tsx
│           ├── sheet.tsx
│           ├── toast.tsx
│           └── tooltip.tsx
├── .vscode
│   └── settings.json
├── components.json
├── .env.example
├── eslint.config.js
├── .gitignore
├── LICENSE
├── next.config.mjs
├── package.json
├── package-lock.json
├── playwright.config.ts
├── postcss.config.mjs
├── prettier.config.js
├── .prettierignore
├── proxy.ts
├── README.md
├── tsconfig.json
├── vitest.config.ts
└── vitest.setup.ts

