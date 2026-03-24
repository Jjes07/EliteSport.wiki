# Guía de Estilo de Programación - EliteSport

## Introducción

En el proyecto **EliteSport**, utilizamos **Laravel Pint** como herramienta oficial de code formatting.

---

## ¿Qué es Laravel Pint?

Laravel Pint es una herramienta que:
- **Formatea automáticamente** el código PHP según los estándares de estilo de Laravel
- **Detecta inconsistencias** en indentación, espacios, saltos de línea, etc.
- **Se ejecuta en línea de comandos** de manera simple
- **Es opinionated**: sigue los estándares de PSR-12 adaptados por Laravel

---

## Instalación y Configuración

### Verificar Instalación

Laravel Pint ya está disponible en el proyecto como dependencia de desarrollo. Puedes verificarlo con:

```bash
composer show laravel/pint
```

## Uso de Laravel Pint

### Verificar Estilo del Código (Sin Cambios)

Para revisar qué archivos no cumplen con el estilo sin hacer cambios:

```bash
./vendor/bin/pint --test
```

O más verboso:

```bash
./vendor/bin/pint --test --verbose
```

### Aplicar Formatos Automáticamente

Para que Pint corrija automáticamente los archivos:

```bash
./vendor/bin/pint
```

### Formatear un Archivo Específico

```bash
./vendor/bin/pint app/Models/Product.php
```

### Formatear una Carpeta Específica

```bash
./vendor/bin/pint app/Http/Controllers
```

---

## Integración en el Flujo de Trabajo

### Antes de hacer Commit

**Muy importante**: Ejecuta Pint antes de hacer commit:

```bash
./vendor/bin/pint
git add .
git commit -m "Tu mensaje de commit"
```
---
## Comandos Útiles Resumen

| Comando | Acción |
|---------|--------|
| `./vendor/bin/pint` | Formatea todo el código |
| `./vendor/bin/pint --test` | Verifica sin cambios |
| `./vendor/bin/pint app/` | Formatea solo `app/` |
| `./vendor/bin/pint --verbose` | Muestra detalles de cambios |

---

## Excepciones y Configuración Avanzada

Si necesitas excluir carpetas o archivos de Pint, edita `pint.json`:

```json
{
    "preset": "laravel",
    "exclude": [
        "vendor",
        "storage",
        "bootstrap/cache"
    ]
}
```
