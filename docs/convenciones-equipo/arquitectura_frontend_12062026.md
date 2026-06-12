# Arquitectura Frontend

## Estructura de Carpetas

```
src/
├── index.html
├── main.ts
├── styles.css
└── app/
    ├── app.config.ts
    ├── app.css
    ├── app.html
    ├── app.routes.ts
    ├── app.spec.ts
    ├── app.ts
    ├── features/
    │   ├── auth/
    │   │   ├── interface/
    │   │   ├── mapper/
    │   │   ├── services/
    │   │   └── providers/
    │   └── certificado-a/
    │       ├── guard/
    │       ├── interfaces/
    │       ├── mapper/
    │       ├── services/
    │       └── providers/
    ├── infraestructure/
    │   ├── configs/
    │   ├── environments/
    │   │   ├── environment.dev.ts
    │   │   ├── environment.prod.ts
    │   │   └── environment.ts
    │   ├── guards/
    │   ├── home/
    │   ├── interceptors/
    │   ├── interfaces/
    │   │   └── auth.interface.ts
    │   ├── pipes/
    │   └── services/
    └── presentation/
        ├── pages/
        │   ├── auth/
        │   │   ├── auth.routes.ts
        │   │   └── login.component.ts
        │   ├── private/
        │   │   ├── certificado-a/
        │   │   ├── login.component.ts
        │   │   ├── home-private.component.ts
        │   │   ├── private-layout.component.ts
        │   │   └── private.routes.ts
        │   └── public/
        │       ├── home-public.component.ts
        │       ├── public-layout.component.ts
        │       └── public.routes.ts
        └── shared/
            ├── components/
            │   ├── footer.component.ts
            │   └── header.component.ts
            └── ui/
                ├── button.ts
                └── input.ts
```

## Nomenclaturas

### Componentes

Usar `kebab-case` para archivos:

```
user-profile.component.ts
login-form.component.ts
header.component.ts
```

### Funciones

Usar `camelCase`:

```typescript
userProfile();
loginForm();
getHeaderData();
```

### Clases

Usar `PascalCase`:

```typescript
class UserProfile {}
class LoginForm {}
class HeaderService {}
```
