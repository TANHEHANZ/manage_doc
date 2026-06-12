# Arquitectura Backend

## Estructura de Carpetas

```
src/
│
├── common/
│   ├── decorators/
│   │   ├── current-user.decorator.ts
│   │
│   ├── dto/
│   │   ├── pagination-query.dto.ts
│   │   ├── index.ts
│   │
│   ├── enums/
│   │   ├── order.enum.ts
│   │   ├── index.ts
│   │
│   ├── exceptions/
│   │   ├── bad-request.exception.ts
│   │   ├── not-found.exception.ts
│   │   ├── index.ts
│   │
│   ├── filters/
│   │   ├── http-exception.filter.ts
│   │
│   ├── guards/
│   │   ├── roles.guard.ts
│   │
│   ├── interceptors/
│   │   ├── response.interceptor.ts
│   │
│   ├── pipes/
│   │   ├── parse-uuid.pipe.ts
│   │
│   ├── utils/
│   │   ├── hash.util.ts
│   │   ├── date.util.ts
│   │
│   └── common.module.ts
│
├── config/
│   ├── app.config.ts
│   ├── database.config.ts
│   ├── jwt.config.ts
│   ├── cors.config.ts
│   ├── validation.config.ts
│
├── database/
│   ├── entities/
│   │   ├── base.entity.ts
│   │
│   ├── migrations/
│   │   └── .gitkeep
│   │
│   ├── seeders/
│   │   ├── user.seeder.ts
│   │
│   ├── factories/
│   │   ├── user.factory.ts
│   │
│   ├── database.module.ts
│   ├── database.providers.ts
│   └── data-source.ts
│
├── modules/
│   ├── auth/
│   │   ├── schemas/
│   │   │   ├── login.schema.ts
│   │   │   ├── register.schema.ts
│   │   │   ├── index.ts
│   │   │
│   │   ├── responses/
│   │   │   ├── login-response.dto.ts
│   │   │   ├── auth-response.dto.ts
│   │   │
│   │   ├── guards/
│   │   │   ├── jwt-auth.guard.ts
│   │   │
│   │   ├── strategies/
│   │   │   ├── jwt.strategy.ts
│   │   │
│   │   ├── auth.controller.ts
│   │   ├── auth.service.ts
│   │   └── auth.module.ts
│   │
│   ├── users/
│   │   ├── schemas/
│   │   │   ├── create-user.schema.ts
│   │   │   ├── update-user.schema.ts
│   │   │   ├── index.ts
│   │   │
│   │   ├── responses/
│   │   │   ├── user-response.dto.ts
│   │   │   ├── users-list-response.dto.ts
│   │   │   ├── index.ts
│   │   │
│   │   ├── mappers/
│   │   │   ├── user.mapper.ts
│   │   │
│   │   ├── entities/
│   │   │   ├── user.entity.ts
│   │   │
│   │   ├── enums/
│   │   │   ├── user-role.enum.ts
│   │   │
│   │   ├── users.controller.ts
│   │   ├── users.service.ts
│   │   └── users.module.ts
│
├── app.module.ts
└── main.ts
```

**Consideraciones:**

- Adaptación de inyección de datos por servicios → Mapper
- Usar ZOD para validaciones de esquemas y manejo de errores

## Convención de Nombres (Backend)

En este proyecto se utiliza `camelCase` dentro del código del backend y `snake_case` para los nombres de columnas en la base de datos.

**Convención:**

- Código backend → `camelCase`
- Base de datos → `snake_case`
- Entidades TypeScript → propiedades en `camelCase`
- Columnas SQL → nombres en `snake_case`

**Ejemplo:**

```typescript
firstName: string;
lastName: string;
createdAt: Date;
isActive: boolean;
```

## Respuestas Estándar

### Respuesta Común

```json
{
  "message": "Usuarios obtenidos correctamente",
  "data": [
    {
      "id": "uuid",
      "firstName": "Juan",
      "lastName": "Pérez",
      "email": "juan@gmail.com"
    }
  ]
}
```

### Respuesta de Listados

```json
{
  "message": "Usuarios obtenidos correctamente",
  "data": {
    "items": [
      {
        "id": "uuid",
        "firstName": "Juan",
        "lastName": "Pérez",
        "email": "juan@gmail.com"
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 10,
      "total": 100,
      "totalPages": 10
    }
  }
}
```

### Respuesta de Validaciones

El error se debe identificar con el HTTP code correspondiente.

```json
{
  "message": [
    "El correo no tiene un formato válido",
    "La contraseña debe tener mínimo 8 caracteres"
  ]
}
```

### Respuesta de Error

```json
{
  "message": "Error de validación"
}
```

### Handle Catch

Manejo de errores y respuestas mediante middleware.
