# Shopy

Plantilla web estática para tienda de ropa deportiva y camisetas de fútbol, con catálogo interactivo, vistas de carrito y favoritos, autenticación y panel de administración responsivo.

![Vista previa de Shopy](https://github.com/user-attachments/assets/bec2866e-3119-4c65-a606-b6abb16ee087)

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/es/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)](https://developer.mozilla.org/es/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=flat-square&logo=javascript&logoColor=111827)](https://developer.mozilla.org/es/docs/Web/JavaScript)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3.0-7952B3?style=flat-square&logo=bootstrap&logoColor=white)](https://getbootstrap.com/)
[![Boxicons](https://img.shields.io/badge/Boxicons-2.1.4-111827?style=flat-square)](https://boxicons.com/)

---

## ¿Qué hace?

Shopy reúne todas las vistas principales de un e-commerce de ropa en el frontend, sin backend ni pasos de compilación:

- **Página principal (`index.html`)**: Barra de navegación adaptable al scroll, galería de fotos con botón "Cargar más fotos" y búsqueda/filtrado por categoría.
- **Catálogo interactivo (`products.html`)**: Filtrado en tiempo real por categoría, rango de precio, tallas (multi-selección), colores (multi-selección), búsqueda por título y solo descuentos, además de ordenación por precio o nombre (`js/products.js`).
- **Detalle de producto (`item.html`)**: Galería con cambio dinámico de imagen principal (`js/main.js`).
- **Carrito y favoritos (`cart.html`, `wishlist.html`)**: Vistas dedicadas para la gestión de artículos seleccionados y productos favoritos.
- **Servicios y contacto (`services.html`, `contact.html`)**: Páginas informativas y formulario de contacto.
- **Autenticación (`login.html`, `register.html`, `forgot.html`)**: Vistas de inicio de sesión, registro y recuperación de contraseña con estilos dedicados (`css/auth.css`).
- **Panel de administración (`dashboard.html`)**: Interfaz de gestión con barra lateral responsiva, submenús desplegables y menús flotantes de notificaciones y perfil (`css/dashboard.css`, `js/dashboard.js`).

## Requisitos y stack

| Capa | Herramienta | Uso práctico |
| :--- | :--- | :--- |
| Estructura | HTML5 | Páginas estáticas de tienda, autenticación y panel |
| Estilos | CSS3 (`style.css`, `auth.css`, `dashboard.css`) | Diseño personalizado para tienda pública, auth y dashboard |
| Framework UI | Bootstrap 5.3.0 (CDN) | Grid responsivo, utilidades y componentes interactivos |
| Interactividad | JavaScript (Vanilla) | Filtros y ordenación de catálogo, galería, sidebar y menús flotantes |
| Iconografía | Boxicons 2.1.4 (CDN) | Iconos de navegación, acciones, filtros y panel |
| Tipografía | Google Fonts (`Nunito`) | Fuente principal en todas las vistas |

## Instalación local

No requiere instalación de dependencias ni compilación; basta con clonar el repositorio y abrir los archivos HTML en un navegador o usar un servidor estático local:

```bash
git clone https://github.com/CristianXDev/Shopy.git
cd Shopy
```

Para servirlo localmente (opcional, recomendado para una navegación limpia):

```bash
# Con Python
python3 -m http.server 8000

# O con Node.js
npx serve .
```

Luego abre `http://localhost:8000` en tu navegador. También puedes abrir `index.html` directamente o usar la extensión **Live Server** de VS Code.

## Páginas principales

| Archivo | Descripción |
| :--- | :--- |
| `index.html` | Página principal de la tienda con galería buscable y filtrable |
| `products.html` | Catálogo con filtros por categoría, precio, talla, color, descuentos y ordenación |
| `item.html` | Vista de detalle de producto con selector de imágenes |
| `cart.html` | Carrito de compras |
| `wishlist.html` | Lista de productos favoritos |
| `services.html` | Página de servicios de la tienda |
| `contact.html` | Página y formulario de contacto |
| `login.html` | Inicio de sesión |
| `register.html` | Creación de cuenta |
| `forgot.html` | Recuperación de contraseña |
| `dashboard.html` | Panel de administración con sidebar responsiva |

## Estructura destacada

```text
Shopy/
├── css/
│   ├── auth.css        # Estilos de login, registro y recuperación
│   ├── dashboard.css   # Estilos del panel de administración
│   └── style.css       # Estilos generales de la tienda pública
├── img/
│   ├── bg/             # Imágenes de fondo
│   └── futbol/         # Imágenes de productos/camisetas de fútbol
├── js/
│   ├── dashboard.js    # Sidebar responsiva, submenús y menús flotantes
│   ├── main.js         # Navbar scroll, galería en index y cambio de imagen en item
│   └── products.js     # Filtros multi-criterio, búsqueda y ordenación del catálogo
├── index.html          # Página principal
├── products.html       # Catálogo de productos
├── item.html           # Detalle de artículo
├── cart.html           # Carrito de compras
├── wishlist.html       # Favoritos
├── services.html       # Servicios
├── contact.html        # Contacto
├── login.html          # Inicio de sesión
├── register.html       # Registro
├── forgot.html         # Recuperar contraseña
└── dashboard.html      # Panel de administración
```

## Notas

- Es un proyecto **frontend estático**: las vistas de carrito, favoritos, autenticación y dashboard representan la interfaz de usuario sin persistencia en servidor.
