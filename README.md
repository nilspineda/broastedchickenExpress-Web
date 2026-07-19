# Broasted Chicken | Bogotá - Landing Page

Sitio web oficial (Landing Page) para **Broasted Chicken Bogotá**, un restaurante especializado en pollo broasted al estilo americano real. 

Este proyecto ha sido migrado y optimizado desde una estructura estática de Bootstrap heredada hacia una arquitectura moderna, rápida y modular utilizando **Astro** y **Tailwind CSS**.

---

## 🚀 Características Principales

*   **⚡ Rendimiento Superior:** Construido con Astro para generar un sitio estático ultra rápido sin Javascript innecesario.
*   **🎨 Diseño Premium:** Estilizado completamente con Tailwind CSS con paletas de colores cálidas e interacciones fluidas.
*   **📱 Responsivo:** Adaptado perfectamente a dispositivos móviles, tablets y pantallas de escritorio.
*   **📍 Sedes Interactivas:** Sección de ubicaciones optimizada mediante pestañas. Solo carga la API de mapas de Google de la sede seleccionada en demanda, ahorrando datos móviles y acelerando la carga inicial en un 90%.
*   **💬 Integración con WhatsApp:** Botón flotante y enlaces directos para facilitar pedidos rápidos.
*   **🔍 SEO Optimizado:** Meta etiquetas estructuradas para mejorar la visibilidad en motores de búsqueda.

---

## 📁 Estructura del Proyecto

```text
/
├── public/
│   ├── favicon.ico
│   └── img/               # Recursos de imágenes optimizados (WebP/SVG/JPG)
├── src/
│   ├── components/        # Componentes modulares (Navbar, Hero, MenuItemCard, etc.)
│   ├── layouts/           # Plantilla base (Layout.astro)
│   ├── pages/
│   │   └── index.astro    # Página principal estructurada
│   └── styles/
│       └── global.css     # Estilos globales e importación de Tailwind CSS
├── astro.config.mjs
├── package.json
└── tsconfig.json
```

---

## 🛠️ Comandos de Desarrollo

Todos los comandos deben ejecutarse desde la raíz del proyecto en una terminal:

| Comando | Acción |
| :--- | :--- |
| `npm install` | Instala todas las dependencias del proyecto. |
| `npm run dev` | Inicia el servidor de desarrollo local en `localhost:4321`. |
| `npm run build` | Compila el sitio web optimizado para producción en `./dist/`. |
| `npm run preview` | Previsualiza localmente el sitio compilado en `./dist/`. |
| `npm run astro ...` | Ejecuta comandos directos de Astro CLI. |

---

## ✍️ Desarrollado por
*   **Nils Pineda** - [Sitio Web / Enlaces](https://nilspineda.com)
