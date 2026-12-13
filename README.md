# MiniInventario — Frontend

Aplicación web de una sola página desarrollada con Angular y TypeScript para la administración de inventario. Permite gestionar el catálogo de categorías y productos mediante formularios de alta y edición conectados a un backend REST.

## Funcionalidades

* **Gestión de categorías:** consulta de listado, registro de nuevas categorías y edición por identificador.
* **Gestión de productos:** consulta de listado, alta de productos y actualización de registros existentes.
* **Enrutamiento SPA:** navegación entre vistas con parámetros dinámicos (`:id`) mediante `@angular/router`.
* **Consumo de API REST:** capa de servicios dedicada (`categoria-service` y `producto-service`) con soporte de proxy local (`proxy.conf.json`) y configuración para entorno de producción (`environments.prod.ts`).
* **Interfaz responsiva:** barra de navegación y vistas maquetadas con Bootstrap.

| Ruta | Vista | Descripción |
| :--- | :--- | :--- |
| `/Home` | `Home` | Pantalla principal (redirección por defecto desde `/`) |
| `/ListaCategoria` · `/ListaCategorias` | `ListaCategoria` | Listado general de categorías |
| `/CategoriaForm` · `/CategoriaForm/:id` | `CategoriaForm` | Creación y edición de categorías |
| `/ListaProducto` · `/ListaProductos` | `ListaProducto` | Listado general de productos |
| `/ProductoForm` · `/ProductoForm/:id` | `ProductoForm` | Creación y edición de productos |
