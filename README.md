# FerreGest - Backend

Backend de **FerreGest**, una aplicación de gestión de inventario para ferretería desarrollada como parte del Trabajo Final Integrador (TPI) de la Tecnicatura Universitaria en Programación de la UTN - Facultad Regional Bahía Blanca.

El sistema provee una API RESTful modular bajo el prefijo `/api/v1` que permite administrar **Productos**, **Categorías**, **Proveedores**, **Movimientos de Stock** y **Autenticación por Roles (RBAC)**, ofreciendo operaciones CRUD completas, búsqueda, filtros combinados, ordenamiento dinámico y paginación.

---

## Despliegue en Producción

* **Frontend (Vercel):** https://ferreteria-fronted-ts6q.vercel.app
* **Backend API (Render):** https://ferreteria-backend-4p18.onrender.com

---

## Tecnologías utilizadas

- **Node.js** – Entorno de ejecución en servidor.
- **TypeScript** – Superset tipado de JavaScript para mayor seguridad y mantenibilidad.
- **Express** – Framework web para el desarrollo de la API REST.
- **CORS** – Middleware para habilitar solicitudes cruzadas desde el frontend.
- **dotenv** – Gestión de variables de entorno.

---

## Funcionalidades principales

- **Autenticación y Control de Acceso por Roles (RBAC):** Soporte para perfiles `Administrador`, `Encargado` y `Empleado` con cuentas precargadas para pruebas.
- **Gestión de Productos:** CRUD completo, validación de códigos únicos, control de stock mínimo y alertas de reposición.
- **Gestión de Categorías:** CRUD completo para clasificación de rubros y familias de artículos.
- **Gestión de Proveedores:** CRUD completo del padrón comercial de distribuidores.
- **Trazabilidad de Movimientos de Stock:** Registro de entradas y salidas con validación de existencia de producto y actualización automática de stock.
- **Consultas avanzadas:** Búsqueda por texto, filtros específicos, ordenamiento ascendente/descendente (`sortBy`, `order`) y paginación (`page`, `limit`).
- **Respuestas estandarizadas:** Todas las rutas responden bajo el contrato uniforme `{ msg, code, data }`.

---

## Estructura del proyecto

```text
ferreteria-backend/
│
├── src/
│   ├── controllers/       # Recepción de requests HTTP y construcción de respuestas
│   ├── middlewares/       # Manejo de errores, validaciones y control de rutas
│   ├── models/            # Interfaces y tipos de entidades del dominio
│   ├── repositories/      # Acceso y persistencia de datos en memoria
│   ├── routes/            # Definición de endpoints bajo /api/v1
│   ├── services/          # Lógica de negocio y reglas de validación
│   └── index.ts           # Punto de entrada y configuración del servidor Express
│
├── FerreGest-API.postman_collection.json   # Colección de pruebas Postman v2.1
├── package.json
├── package-lock.json
└── tsconfig.json
```

---

## Instalación y ejecución

### Requisitos previos

- **Node.js** (v18 o superior)
- **npm**

### 1. Clonar el repositorio e instalar dependencias

```bash
git clone [https://github.com/JuanBraun/ferreteria-backend.git](https://github.com/JuanBraun/ferreteria-backend.git)
cd ferreteria-backend
npm install
```

### 2. Configurar variables de entorno

Crear un archivo `.env` en la raíz del proyecto (opcional, por defecto utiliza el puerto `3000`):

```env
PORT=3000
```

### 3. Comandos disponibles

- **Modo desarrollo** (con recarga automática):
  ```bash
  npm run dev
  ```
- **Compilar TypeScript a JavaScript** (genera `dist/`):
  ```bash
  npm run build
  ```
- **Ejecutar versión compilada en producción**:
  ```bash
  npm start
  ```

Por defecto, el servidor queda activo en `http://localhost:3000` y la API responde en `http://localhost:3000/api/v1`.

---

## Usuarios de prueba (Roles)

Para facilitar la evaluación del sistema sin necesidad de registro previo, el repositorio de usuarios incluye cuentas precargadas para los tres niveles de permisos:

| Rol | Permisos en el sistema |
|---|---|
| **Administrador** | Acceso total: crear, editar y eliminar en todos los módulos. |
| **Encargado** | Gestión operativa: crea y edita en todos los módulos; elimina proveedores y movimientos. |
| **Empleado** | Operación de mostrador: consulta catálogo/categorías y registra nuevos movimientos de stock. |

*(Consultar las credenciales específicas en el repositorio de autenticación o en la pantalla de inicio de sesión del frontend).*

---

## Endpoints disponibles

Ruta base de la API:

```text
/api/v1
```

### Autenticación

| Método | Endpoint | Descripción |
|---|---|---|
| `POST` | `/api/v1/auth/login` | Iniciar sesión y obtener datos del usuario y rol |
| `POST` | `/api/v1/auth/register` | Registrar un nuevo usuario |

### Productos (`/api/v1/productos`)

| Método | Endpoint | Descripción |
|---|---|---|
| `GET` | `/api/v1/productos` | Listar productos con paginación, búsqueda y filtros |
| `GET` | `/api/v1/productos/:id` | Obtener detalle de un producto por ID |
| `POST` | `/api/v1/productos` | Crear un nuevo producto |
| `PATCH` | `/api/v1/productos/:id` | Actualizar parcialmente un producto |
| `DELETE` | `/api/v1/productos/:id` | Eliminar un producto |

### Categorías (`/api/v1/categorias`)

| Método | Endpoint | Descripción |
|---|---|---|
| `GET` | `/api/v1/categorias` | Listar categorías paginadas |
| `GET` | `/api/v1/categorias/:id` | Obtener una categoría por ID |
| `POST` | `/api/v1/categorias` | Crear una nueva categoría |
| `PATCH` | `/api/v1/categorias/:id` | Actualizar una categoría |
| `DELETE` | `/api/v1/categorias/:id` | Eliminar una categoría |

### Proveedores (`/api/v1/proveedores`)

| Método | Endpoint | Descripción |
|---|---|---|
| `GET` | `/api/v1/proveedores` | Listar proveedores paginados |
| `GET` | `/api/v1/proveedores/:id` | Obtener un proveedor por ID |
| `POST` | `/api/v1/proveedores` | Registrar un nuevo proveedor |
| `PATCH` | `/api/v1/proveedores/:id` | Actualizar datos de un proveedor |
| `DELETE` | `/api/v1/proveedores/:id` | Eliminar un proveedor |

### Movimientos de Stock (`/api/v1/movimientos`)

| Método | Endpoint | Descripción |
|---|---|---|
| `GET` | `/api/v1/movimientos` | Listar historial de movimientos (entradas y salidas) |
| `GET` | `/api/v1/movimientos/:id` | Obtener detalle de un movimiento por ID |
| `POST` | `/api/v1/movimientos` | Registrar ingreso o egreso y actualizar stock del producto |
| `PATCH` | `/api/v1/movimientos/:id` | Modificar un movimiento registrado |
| `DELETE` | `/api/v1/movimientos/:id` | Eliminar un movimiento |

---

## Paginación, filtros y formato de respuesta

Los endpoints de listado aceptan los siguientes parámetros de consulta (*query params*):

| Parámetro | Descripción | Ejemplo |
|---|---|---|
| `page` | Número de página (por defecto `1`) | `?page=1` |
| `limit` | Cantidad de registros por página (por defecto `10`) | `?limit=10` |
| `sortBy` | Campo de ordenamiento | `?sortBy=nombre` |
| `order` | Dirección (`asc` o `desc`) | `?order=asc` |
| `search` | Búsqueda por texto | `?search=taladro` |

### Estructura estándar de respuesta

```json
{
  "msg": "Listado obtenido correctamente",
  "code": 200,
  "data": {
    "items": [],
    "meta": {
      "total": 0,
      "page": 1,
      "limit": 10,
      "totalPages": 1
    }
  }
}
```

---

## Pruebas con Postman

En la raíz de este repositorio se incluye el archivo **`FerreGest-API.postman_collection.json`** (formato Collection v2.1) con los 20 endpoints organizados en 4 carpetas (`Productos`, `Categorías`, `Proveedores` y `Movimientos`).

1. Abrir **Postman** y hacer clic en **Import**.
2. Seleccionar el archivo `FerreGest-API.postman_collection.json`.
3. En la pestaña **Variables** de la colección `FerreGest API v1`, verificar la variable `url_backend` (configurada por defecto en `http://localhost:3000/api/v1`, o reemplazarla por la URL desplegada en Render).

---

## Almacenamiento de datos

El sistema utiliza repositorios en memoria precargados con datos iniciales de ferretería para facilitar las pruebas funcionales de la API y del cliente web sin dependencias externas.

> **Nota:** Al tratarse de persistencia en memoria, los cambios realizados durante la ejecución se restablecen a su estado inicial cada vez que se reinicia el servidor.