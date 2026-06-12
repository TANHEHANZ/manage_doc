# Versionamiento

Los sistemas deben utilizar versionado semántico usando `npm version`.

## Formato

```
MAJOR.MINOR.PATCH

Ejemplo:
1.0.0
1.1.0
1.1.1
```

## MAJOR - Cambios Incompatibles

- Cambios que rompen la API
- Eliminación de funcionalidad existente
- Cambios en el modelo de datos
- Cambios que obligan a actualizar clientes o integraciones

## MINOR - Nuevas Funcionalidades

- Nuevo módulo
- Nueva funcionalidad
- Nueva ruta de API
- Nuevas opciones en el sistema

## PATCH - Corrección de Errores

- Corrección de bugs
- Ajustes visuales
- Mejora de rendimiento
- Corrección de seguridad pequeña

## Regla Simple para el Equipo

- `PATCH` → arreglé algo
- `MINOR` → agregué algo
- `MAJOR` → rompí algo que existía antes

**Nota:** Todo aumento de versionamiento pasa en staging
