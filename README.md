# MiniInventario — Frontend

Aplicación web de una sola página desarrollada con Angular y TypeScript para la administración de inventario. Permite gestionar el catálogo de categorías y productos mediante formularios de alta y edición conectados a un backend REST.

## Funcionalidades

* **Gestión de categorías:** consulta de listado, registro de nuevas categorías y edición por identificador.
* **Gestión de productos:** consulta de listado, alta de productos y actualización de registros existentes.
* **Enrutamiento SPA:** navegación entre vistas con parámetros dinámicos (`:id`) mediante `@angular/router`.
* **Consumo de API REST:** capa de servicios dedicada (`categoria-service` y `producto-service`) con soporte de proxy local (`proxy.conf.json`) y configuración para entorno de producción (`environments.prod.ts`).
* **Interfaz responsiva:** barra de navegación y vistas maquetadas con Bootstrap.

## Rutas Principales
| Ruta | Vista | Descripción |
| :--- | :--- | :--- |
| `/Home` | `Home` | Pantalla principal |
| `/ListaCategoria` · `/ListaCategorias` | `ListaCategoria` | Listado general de categorías |
| `/CategoriaForm` · `/CategoriaForm/:id` | `CategoriaForm` | Creación y edición de categorías |
| `/ListaProducto` · `/ListaProductos` | `ListaProducto` | Listado general de productos |
| `/ProductoForm` · `/ProductoForm/:id` | `ProductoForm` | Creación y edición de productos |

## Requisitos previos

* [Node.js](https://nodejs.org/) y `npm`
* Angular CLI (`npm install -g @angular/cli`)
* Servicio backend de inventario en ejecución (local o remoto)

## Instalación y ejecución local

1. Clona el repositorio
   ```bash
   git clone [https://github.com/CindyCastillo215/mini-inventario-frontend.git](https://github.com/CindyCastillo215/mini-inventario-frontend.git)
   cd mini-inventario-frontend
   ```
2. Instala las dependencias
   ```bash
   npm install
   ```
3. Inicia el servidor de desarrollo usando el proxy configurado
   ```bash
   ng serve --proxy-config proxy.conf.json
   ```
4. Abre `http://localhost:4200/` en el navegador.

## Tecnologías

* Angular
* TypeScript
* HTML5 y CSS3
* Bootstrap
