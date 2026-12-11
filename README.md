# EliCrochet Ecommerce

Tienda en línea para una microempresa ecuatoriana de artesanías en crochet.

[Visitar la demo](https://elicrochet-demo.onrender.com) · [Portafolio](https://leandrorubio-73456.github.io/portafolio/proyectos/elicrochet.html)

![Inicio de la tienda EliCrochet](public/screenshots/home.png)

## Funciones principales

- Catálogo por categorías, carrito y checkout con PayPhone; la demo utiliza pagos simulados.
- Pedidos personalizados con cotización y pago desde la cuenta del cliente.
- Reseñas de compradores y acceso con cuenta propia o Google.
- Panel de administración con gestión de productos, órdenes y reportes.

## Tecnologías

Laravel 12 · PHP 8.4 · MySQL o SQLite · Blade · Bootstrap 5 · PayPhone · Pest.

## Desarrollo local

Requiere PHP 8.4, Composer 2, Node.js 20 y npm.

```bash
git clone https://github.com/LeandroRubio-73456/elicrochet-ecommerce.git
cd elicrochet-ecommerce
composer run setup
composer run dev
```

Abre `http://localhost:8000`. La instalación con Docker y la configuración de servicios están en [docs/instalacion.md](docs/instalacion.md).

## Acceso a la demo

- Cliente: `test@example.com`
- Administrador: `admin@elicrochet.com`
- Contraseña para ambas cuentas: `password`.
