# Documentación del Proyecto: Antigüedades Sthandier

## Descripción General

Este proyecto es una tienda virtual de antigüedades desarrollada con **React** y **Vite**. Permite a los usuarios explorar productos, conocer la historia de la tienda, contactar y resolver dudas frecuentes. Utiliza **Material UI** para la interfaz y **React Router** para la navegación.

---

## Estructura del Proyecto

```
├── public/
│   └── vite.svg
├── src/
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   ├── main.jsx
│   ├── assets/
│   ├── img/
│   ├── Json/
│   │   ├── data.json
│   │   └── dataPreguntas.json
│   ├── components/
│   │   ├── Banner.jsx
│   │   ├── Carrousel.jsx
│   │   ├── Footer.jsx
│   │   ├── Formulario.jsx
│   │   ├── Header.jsx
│   │   ├── Preguntas_F.jsx
│   │   ├── Quienes_somos.jsx
│   │   └── Tarjeta_Servicio.jsx
│   └── pages/
│       ├── Contacto.jsx
│       ├── Home.jsx
│       ├── Preguntas.jsx
│       ├── Productos.jsx
│       └── Somos.jsx
├── index.html
├── package.json
├── vite.config.js
└── eslint.config.js
```

---

## Principales Componentes y Páginas

### [src/App.jsx](src/App.jsx)
- **Función:** Punto de entrada de la app, define las rutas principales usando React Router.
- **Rutas:**
  - `/` → Home
  - `/products` → Productos
  - `/contacto` → Contacto
  - `/nosotros` → Quienes Somos
  - `/preguntas` → Preguntas Frecuentes

### [src/pages/Home.jsx](src/pages/Home.jsx)
- **Función:** Página de inicio. Muestra el [`Header`](src/components/Header.jsx), el [`Banner`](src/components/Banner.jsx) y el [`Footer`](src/components/Footer.jsx).

### [src/pages/Productos.jsx](src/pages/Productos.jsx)
- **Función:** Página de productos. Incluye [`Header`](src/components/Header.jsx), [`Carrousel`](src/components/Carrousel.jsx), [`Tarjeta_Servicio`](src/components/Tarjeta_Servicio.jsx) y [`Footer`](src/components/Footer.jsx).

### [src/pages/Contacto.jsx](src/pages/Contacto.jsx)
- **Función:** Página de contacto. Muestra un formulario de contacto personalizado usando [`Formulario`](src/components/Formulario.jsx).

### [src/pages/Somos.jsx](src/pages/Somos.jsx)
- **Función:** Página "Quiénes Somos". Presenta la historia y misión de la tienda con [`Quienes_somos`](src/components/Quienes_somos.jsx).

### [src/pages/Preguntas.jsx](src/pages/Preguntas.jsx)
- **Función:** Página de preguntas frecuentes. Usa [`Preguntas_F`](src/components/Preguntas_F.jsx) para mostrar un acordeón con preguntas y respuestas.

---

## Componentes Destacados

- [`Header`](src/components/Header.jsx): Barra de navegación superior con menú responsivo.
- [`Footer`](src/components/Footer.jsx): Pie de página con enlaces a redes sociales.
- [`Banner`](src/components/Banner.jsx): Banner principal con imagen de fondo y botón de navegación.
- [`Carrousel`](src/components/Carrousel.jsx): Carrusel de imágenes de productos recientes.
- [`Tarjeta_Servicio`](src/components/Tarjeta_Servicio.jsx): Tarjetas de productos generadas dinámicamente desde [`src/Json/data.json`](src/Json/data.json).
- [`Formulario`](src/components/Formulario.jsx): Formulario de contacto validado.
- [`Preguntas_F`](src/components/Preguntas_F.jsx): Acordeón de preguntas frecuentes, datos desde [`src/Json/dataPreguntas.json`](src/Json/dataPreguntas.json).
- [`Quienes_somos`](src/components/Quienes_somos.jsx): Sección descriptiva sobre la tienda.

---

## Datos

- **Productos:** En [`src/Json/data.json`](src/Json/data.json).
- **Preguntas frecuentes:** En [`src/Json/dataPreguntas.json`](src/Json/dataPreguntas.json).

---

## Instalación y Uso

1. Instala dependencias:
   ```sh
   npm install
   ```
2. Inicia el servidor de desarrollo:
   ```sh
   npm run dev
   ```
3. Accede a la app en `http://localhost:5173` (o el puerto que indique Vite).

---

## Dependencias Principales

- React
- React Router DOM
- Material UI
- Vite

---

## Scripts

- `npm run dev`: Inicia el servidor de desarrollo.
- `npm run build`: Compila la app para producción.
- `npm run preview`: Previsualiza la app compilada.
- `npm run lint`: Ejecuta ESLint.

---

## Licencia

Proyecto de ejemplo para fines educativos.