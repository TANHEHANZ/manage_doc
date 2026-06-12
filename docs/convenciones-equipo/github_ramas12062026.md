# GitHub y Manejo de Ramas

## Ramas Principales

```
main          → Código en producción
staging       → Entorno de pruebas
develop       → Desarrollo activo
```

## Estructura de Sub Ramas

```
Sub ramas de desarrollo
├── Feature  | Ejm: feature/tsk-CLICKUPCODE-nombre_funcionalidad
├── Bugfix   | Ejm: bugfix/tsk-CLICKUPCODE-descripcion-error
└── Hotfix   | Ejm: hotfix/tsk-CLICKUPCODE-error-produccion
```

**Ejemplos:**

- `feature/tsk-86e1uqt7a-add_login_page`
- `bugfix/tsk-86et45a-fix_input_mail_login`
- `hotfix/tsk-86ea343fa-increment_version`

## Flujos de Trabajo

**Desarrollo:**

```
develop → newbranch → pull request → develop
```

**Staging:**

```
develop → staging
```

**Producción:**

```
staging → main
```

## Requisitos de Pull Requests

- Todo cambio debe realizarse mediante Pull Request (PR)
- Todo PR debe ser aprobado por mínimo 1 revisor antes del merge
- Se debe realizar revisión de código, convenciones, espaciados, etc.

## Restricciones

**No se permite:**

- Push directo a `main`
- Push directo a `staging`
