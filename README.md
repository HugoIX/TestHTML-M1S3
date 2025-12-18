# Blogr Landing Page - Solución de Prueba Técnica

Este proyecto es la maquetación de una landing page para **Blogr**, basada en el reto de Frontend Mentor. El objetivo principal fue replicar un diseño profesional aplicando buenas prácticas de desarrollo web moderno, accesibilidad y diseño responsivo.

## 🚀 Tecnologías Utilizadas

- **HTML5 Semántico**: Uso de etiquetas estructurales para mejorar el SEO y la accesibilidad.
- **CSS3 Moderno**: Implementación de **CSS Grid** y **Flexbox** para el diseño del layout.
- **Variables CSS (:root)**: Creación de un sistema de diseño consistente para colores y tipografía.
- **Metodología BEM**: Organización de clases para un código escalable y fácil de leer.

## 🛠️ Decisiones Técnicas Relevantes

### 1. Enfoque Mobile-First
Se desarrolló primero la versión móvil para asegurar que el contenido fuera legible en pantallas pequeñas. Posteriormente, se utilizaron **Media Queries** (mínimo 1024px) para expandir el diseño a escritorio, permitiendo una transición fluida.

### 2. Combinación de Flexbox y CSS Grid
- **Flexbox**: Se utilizó principalmente en la navegación (`nav`) y el `header` para la alineación de elementos en una sola dirección (horizontal o vertical).
- **Grid**: Se implementó en las secciones de contenido para manejar el reordenamiento de columnas. Por ejemplo, en la sección del portátil, se invirtió el orden de la imagen y el texto entre móvil y escritorio usando `grid-column` y `grid-row`.

### 3. Tipografía Fluida
Se utilizó la función `clamp()` en los encabezados principales (`h1`). Esto permite que el tamaño de la fuente se ajuste dinámicamente al tamaño de la pantalla sin necesidad de definir múltiples tamaños manuales.

### 4. Accesibilidad y Microinteracciones
- Se añadieron estados `:hover` y `:active` con transiciones suaves para mejorar la experiencia de usuario.
- Se implementaron estados `:focus-visible` para garantizar que la navegación mediante teclado sea clara y funcional.

## 🌐 Enlaces

- **Repositorio**: [TU_URL_DE_GITHUB_AQUÍ]
- **Sitio Desplegado**: [TU_URL_DE_VERCEL_O_NETLIFY_AQUÍ]

## ✅ Checklist de Validación

- [x] Visualización correcta en Desktop, Tablet y Mobile.
- [x] Navegación usable mediante teclado (Tab index).
- [x] Estados visuales de botones y enlaces implementados.
- [x] HTML validado y semántico.
- [x] Despliegue funcional en plataforma externa.