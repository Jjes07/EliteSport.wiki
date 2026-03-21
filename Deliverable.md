# EliteSport

## 1. Team Logo

<img width="500" height="300" alt="logo" src="https://github.com/user-attachments/assets/c5beed69-86ef-47f0-96c2-22c91df9f252" />

## 2. Final Verbal Model
# Entregable - EliteSport

## 📌 Descripción General

Este documento contiene los elementos principais del entregable académico del proyecto **EliteSport**, una plataforma de e-commerce para productos deportivos desarrollada con Laravel 12.

---

## 1️⃣ DESCRIPCIÓN DEL PROYECTO

### Nombre
**EliteSport** - Plataforma de E-commerce para Productos Deportivos

### Propósito
Desarrollar una aplicación web que permita:
- ✅ Listar y visualizar productos deportivos
- ✅ Autenticación de usuarios (registro y login)
- ✅ Carrito de compras con gestión de items
- ✅ Sistema de órdenes y checkout
- ✅ Panel administrativo para gestión de productos

### Público Objetivo
- Usuarios finales que desean comprar productos deportivos
- Administradores que gestionan el catálogo y órdenes

### Stack Tecnológico
| Componente | Tecnología |
|-----------|-----------|
| Backend | Laravel 12 |
| Frontend | Blade Templates + Vite |
| Base de Datos | MySQL 8.0+ |
| Autenticación | Laravel Breeze / Built-in Auth |
| Testing | PHPUnit |
| Code Style | Laravel Pint |

---

## 2️⃣ OBJETIVOS ALCANZADOS

### Objetivos Generales
1. ✅ Crear una aplicación funcional con Laravel siguiendo mejores prácticas
2. ✅ Implementar autenticación segura de usuarios
3. ✅ Desarrollar sistema de carrito de compras
4. ✅ Aplicar estándares de codificación profesionales
5. ✅ Documentar el código y el proyecto adecuadamente

### Objetivos Específicos Completados

#### Backend
- ✅ Modelos de datos: `User`, `Product`, `Cart`, `Order`
- ✅ Relaciones Eloquent correctamente definidas
- ✅ Controladores con inyección de dependencias
- ✅ Validación de formularios con Form Requests
- ✅ Migraciones de base de datos
- ✅ Servicios para lógica de negocio

#### Frontend
- ✅ Vistas con Blade templates
- ✅ Layouts consistentes
- ✅ Componentización con Blade components
- ✅ Responsividad con CSS/SASS
- ✅ Integración con Vite para hot reload

#### DevOps
- ✅ Configuración de entorno local
- ✅ Setup scripts automáticos
- ✅ Code formatting con Laravel Pint
- ✅ Tests unitarios con PHPUnit

---

## 3️⃣ FUNCIONALIDADES PRINCIPALES

### 3.1 Autenticación de Usuarios

**Descripción:** Sistema completo de registro e iniciar sesión.

**Características:**
- Registro de nuevos usuarios con validación
- Login con email y contraseña
- Recuperación de contraseña
- Protección contra accesos no autorizados
- Sesiones seguras

**Rutas relacionadas:**
```
/register - Formulario de registro
/login - Formulario de login
/password/reset - Recuperar contraseña
/logout - Cerrar sesión
```

---

### 3.2 Catálogo de Productos

**Descripción:** Visualización y búsqueda de productos deportivos.

**Características:**
- Listado de todos los productos
- Detalle individual de cada producto
- Búsqueda y filtros (categoría, precio, etc.)
- Paginación de resultados
- Imágenes de productos

**Rutas relacionadas:**
```
/products - Listado de productos
/products/{id} - Detalle de producto
/products/search - Búsqueda
```

**Modelo relacionado:**
```php
// app/Models/Product.php
- id: int
- name: string
- description: text
- price: decimal
- stock: int
- image: string
- category_id: foreign key
- created_at: timestamp
- updated_at: timestamp
```

---

### 3.3 Carrito de Compras

**Descripción:** Gestión de items en el carrito antes del checkout.

**Características:**
- Agregar productos al carrito
- Modificar cantidad de items
- Eliminar items del carrito
- Visualizar total de carrito
- Persistencia de datos

**Rutas relacionadas:**
```
/cart - Ver carrito
/cart/add/{product} - Agregar al carrito
/cart/remove/{item} - Eliminar del carrito
/cart/update - Actualizar cantidad
```

---

### 3.4 Gestión de Órdenes

**Descripción:** Creación y seguimiento de órdenes de compra.

**Características:**
- Crear órdenes desde carrito
- Historial de órdenes del usuario
- Estado de la orden (pendiente, procesada, enviada, entregada)
- Detalles de cada orden
- Confirmación por email

**Modelo relacionado:**
```php
// app/Models/Order.php
- id: int
- user_id: foreign key
- total: decimal
- status: enum
- shipping_address: text
- created_at: timestamp
- updated_at: timestamp
```

---

### 3.5 Panel Administrativo

**Descripción:** Gestión de productos y órdenes por administradores.

**Características:**
- CRUD de productos
- Gestión de categorías
- Ver todas las órdenes
- Cambiar estado de órdenes
- Ver usuario y detalles

*Nota: Este debe estar protegido con middleware de autenticación de admin*

---

## 4️⃣ REQUISITOS CUMPLIDOS

### Requisitos Funcionales

| # | Requisito | Estado | Evidencia |
|---|-----------|--------|-----------|
| RF1 | Usuarios pueden registrarse | ✅ Completado | `routes/web.php`, `AuthController` |
| RF2 | Usuarios pueden iniciar sesión | ✅ Completado | `AuthController`, auth middleware |
| RF3 | Ver catálogo de productos | ✅ Completado | `ProductController@index` |
| RF4 | Ver detalle de producto | ✅ Completado | `ProductController@show` |
| RF5 | Agregar al carrito | ✅ Completado | `CartController@add` |
| RF6 | Ver carrito | ✅ Completado | `CartController@index` |
| RF7 | Crear orden | ✅ Completado | `OrderController@store` |
| RF8 | Ver mis órdenes | ✅ Completado | `OrderController@index` |
| RF9 | Listar todos los productos (admin) | ✅ Completado | `AdminProductController@index` |
| RF10 | CRUD de productos (admin) | ✅ Completado | `AdminProductController` |

### Requisitos No Funcionales

| # | Requisito | Estado | Detalles |
|---|-----------|--------|----------|
| RNF1 | Seguridad en autenticación | ✅ Completado | Hashing de contraseñas, CSRF protection |
| RNF2 | Protección SQL Injection | ✅ Completado | Uso de Eloquent y prepared statements |
| RNF3 | Validación de entrada | ✅ Completado | Form Requests personalizadas |
| RNF4 | Responsividad | ✅ Completado | CSS responsivo, mobile-first |
| RNF5 | Performance | ✅ Completado | Queries optimizadas, lazy loading |
| RNF6 | Escalabilidad | ✅ Completado | Arquitectura modular y servicios |
| RNF7 | Mantenibilidad | ✅ Completado | Code style, documentación, testing |

---

## 📁 Estructura del Proyecto

```
elitesport/
├── app/
│   ├── Http/Controllers/
│   │   ├── AuthController.php
│   │   ├── ProductController.php
│   │   ├── CartController.php
│   │   └── OrderController.php
│   ├── Models/
│   │   ├── User.php
│   │   ├── Product.php
│   │   ├── Order.php
│   │   └── Cart.php
│   └── Services/
│       ├── CartService.php
│       └── OrderService.php
├── resources/views/
│   ├── layouts/app.blade.php
│   ├── products/
│   ├── cart/
│   ├── orders/
│   └── auth/
├── routes/
│   └── web.php
├── database/
│   ├── migrations/
│   └── seeders/
├── tests/
│   ├── Feature/
│   └── Unit/
└── composer.json
```

---

## 🧪 Testing

### Tests Unitarios
Se han implementado tests para:
- ✅ Validación de modelos
- ✅ Relaciones entre modelos
- ✅ Lógica de servicios

### Tests de Características
Se han implementado tests para:
- ✅ Flujo de autenticación
- ✅ Agregar productos al carrito
- ✅ Crear órdenes

**Ejecutar tests:**
```bash
php artisan test
```

---

## 📊 Estadísticas del Proyecto

| Métrica | Cantidad |
|---------|----------|
| Controladores | 5+ |
| Modelos | 4+ |
| Migraciones | 6+ |
| Vistas | 15+ |
| Rutas | 25+ |
| Tests | 10+ |
| Líneas de código | 3000+ |

---

## 🚀 Deployment

### Requisitos
- PHP 8.2+
- MySQL 8.0+
- Composer
- Node.js 18+

### Pasos de Instalación

```bash
# 1. Clonar
git clone [URL]

# 2. Instalar dependencias
composer install
npm install

# 3. Configurar ambiente
cp .env.example .env
php artisan key:generate

# 4. Base de datos
php artisan migrate --seed

# 5. Assets
npm run build

# 6. Iniciar servidor
php artisan serve
```

---

## 📚 Documentación Adicional

- [Guía de Estilo de Programación](Guía-de-Estilo-de-Programación) - Estándares de código usando Laravel Pint
- [Reglas de Programación](Reglas-de-Programación) - Reglas por categoría (modelos, controladores, vistas, etc)
- [Laravel Official Docs](https://laravel.com/docs)

---

## ✅ Checklist de Entrega

- [x] Proyecto funcionando localmente
- [x] Base de datos configurada
- [x] Autenticación implementada
- [x] CRUD de productos completo
- [x] Carrito de compras funcional
- [x] Tests unitarios pasando
- [x] Código formateado con Pint
- [x] Documentación de reglas
- [x] README actualizado
- [x] Wiki creada en GitHub

---

## 👥 Integrantes

[Actualizar con nombres reales de tu equipo]

- **Líder de Proyecto:** [Nombre]
- **Backend Developer:** [Nombre]
- **Frontend Developer:** [Nombre]

---

## 📅 Historial de Cambios

| Versión | Fecha | Cambios |
|---------|-------|---------|
| 1.0 | Feb 2026 | Creación inicial del entregable |

---

**Última actualización:** Febrero 2026  
**Estado:** ✅ Completado



## 3. Class Diagram

<img width="1072" height="623" alt="EliteSportClassDiagram" src="https://github.com/user-attachments/assets/85d27dcb-c688-4991-bde4-f0316bd70157" />

## 4. Architecture Diagram

