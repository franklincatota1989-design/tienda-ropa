# Kuyay Moda · Tienda en línea de ropa

Proyecto final de **Desarrollo Web 2** (ITQ, 3.er nivel, jornada nocturna) · Franklin Catota

Tienda en línea de un emprendimiento simulado de ropa urbana con identidad andina.
El cliente navega el catálogo, filtra por categoría, arma su carrito y registra su pedido.
El administrador gestiona productos, categorías y pedidos desde un panel protegido con JWT.

| Carpeta | Contenido |
|---|---|
| `ropa-api/` | API REST en Express 5 + PostgreSQL (models, Controllers, routes, middlewares) |
| `ropa-web/` | Aplicación Angular 22 (catálogo, carrito, compra y panel de administración) |
| `database/tienda_ropa.sql` | Script de la base de datos con datos de ejemplo |
| `database/imagenes_cloudinary.sql` | Enlaces de las imágenes alojadas en Cloudinary |
| `postman/` | Colección de Postman con 36 pruebas de la API |

**Tienda publicada:** https://TU-TIENDA.vercel.app · **API:** https://TU-API.onrender.com

## Cómo ejecutar el proyecto en tu computadora

Requisitos: Node.js LTS, pnpm, Angular CLI 22, PostgreSQL y pgAdmin.

### 1. Base de datos
1. En pgAdmin crea la base `tienda_ropa`.
2. Abre el Query Tool de `tienda_ropa` y ejecuta `database/tienda_ropa.sql`.
3. Las imágenes están en **Cloudinary**: la base guarda solo el enlace (`imagen_url`). Para cargarlas ejecuta `database/imagenes_cloudinary.sql` con tus enlaces.

### 2. API (puerto 3000)
```bash
cd ropa-api
pnpm install
cp .env.example .env      # en Windows: copy .env.example .env
# Edita .env: DB_PASSWORD con tu clave de PostgreSQL y un JWT_SECRET largo
pnpm dev
```
Prueba en el navegador: http://localhost:3000/api/productos

### 3. Tienda Angular (puerto 4200)
```bash
cd ropa-web
npm install
ng serve
```
Abre http://localhost:4200

### Acceso al panel de administración
- URL: http://localhost:4200/admin
- Correo: `admin@kuyaymoda.ec` · Clave: `Admin12345`

### Pruebas de la API
Importa `postman/KuyayModa_API.postman_collection.json` (36 pruebas) en Postman y ejecuta las carpetas en orden
(el login guarda el token automáticamente en la variable `{{token}}`).

## Tecnologías
Angular 22 (componentes standalone, signals, rutas, HttpClient, formularios reactivos, guard e interceptor) ·
Cloudinary (imágenes por enlace) · Express 5 · node-postgres (pg) · PostgreSQL · bcryptjs · jsonwebtoken · dotenv · cors.
