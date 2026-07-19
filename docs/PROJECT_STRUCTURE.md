# 📁 هيكل المشروع | Project Structure

## Backend (Django)
```
backend/
├── config/
│   ├── __init__.py
│   ├── settings.py          # Django settings
│   ├── urls.py              # Main URL configuration
│   ├── asgi.py              # ASGI configuration
│   └── wsgi.py              # WSGI configuration
│
├── apps/
│   ├── users/               # User management
│   ├── companies/           # Company profiles
│   ├── jobs/                # Job postings
│   ├── applications/        # Job applications
│   ├── messaging/           # Chat & notifications
│   ├── payments/            # Payment processing
│   └── analytics/           # Reports & analytics
│
├── core/
│   ├── models.py            # Base models
│   ├── views.py             # Base views
│   ├── serializers.py       # Base serializers
│   └── permissions.py       # Custom permissions
│
├── utils/
│   ├── decorators.py
│   ├── validators.py
│   └── helpers.py
│
├── tests/
├── manage.py
└── requirements.txt
```

## Frontend (React)
```
frontend/
├── public/
├── src/
│   ├── components/          # Reusable components
│   ├── pages/               # Page components
│   ├── layouts/             # Layout components
│   ├── hooks/               # Custom hooks
│   ├── store/               # Zustand store
│   ├── services/            # API services
│   ├── utils/               # Utility functions
│   ├── styles/              # Global styles
│   ├── locales/             # i18n translations
│   ├── App.tsx
│   └── main.tsx
│
├── vite.config.ts
├── tsconfig.json
├── tailwind.config.js
└── package.json
```

## Mobile (React Native)
```
mobile/
├── app/
│   ├── screens/
│   ├── components/
│   ├── navigation/
│   ├── store/
│   └── services/
│
├── app.json
└── package.json
```
