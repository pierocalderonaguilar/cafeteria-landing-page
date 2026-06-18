# Milu — Crepería & Cafetería

Landing page de presentación comercial para **Milu**, una crepería y cafetería peruana. El sitio funciona como carta digital y canal de captación de pedidos: presenta la marca, su propuesta de productos (crepes, hamburguesas gourmet y papas especiales) y convierte cada interacción en un pedido directo a través de WhatsApp.

El proyecto está construido íntegramente con **HTML5, CSS3 y JavaScript puro (sin frameworks ni dependencias de build)**, priorizando rendimiento, mantenibilidad y una arquitectura modular fácil de escalar.

---

## Descripción

Milu es un *one-page website* responsive orientado a un negocio gastronómico local. Su objetivo es comunicar la identidad de la marca y reducir al mínimo la fricción entre el visitante y la realización de un pedido.

En lugar de implementar un carrito de compras o backend, el flujo de conversión se apoya en **enlaces profundos a WhatsApp** (`wa.me`) con mensajes pre-rellenados según el producto, una estrategia ligera y efectiva para pequeños negocios sin infraestructura de e-commerce.

El sitio recorre, en una sola página con navegación por anclas, las secciones clave de una experiencia comercial: presentación (hero), propuesta de valor, menú destacado, historia de la marca, galería, testimonios, llamada a la acción y contacto.

### Objetivo del sitio

- Posicionar la identidad visual y emocional de la marca Milu.
- Mostrar los productos estrella y sus precios de referencia.
- Generar pedidos directos vía WhatsApp con el menor número de pasos posible.

### Público objetivo

- Clientes finales locales (Perú) que buscan delivery o consumo de crepes, hamburguesas y papas.
- Usuarios mayoritariamente móviles, de ahí el enfoque *mobile-first* en el diseño responsive.

---

## Características

- **Preloader animado** con transición suave hasta la carga completa de la página.
- **Navbar fija e inteligente** que cambia de estilo al hacer scroll.
- **Menú móvil tipo hamburguesa** con animación de apertura/cierre a pantalla completa.
- **Scroll suave** en todos los enlaces de ancla, con compensación de la altura de la navbar.
- **Animaciones de aparición al hacer scroll** (`fade-up`, `fade-left`, `fade-right`) mediante `IntersectionObserver`, sin librerías externas.
- **Efecto parallax** sobre elementos decorativos flotantes del hero.
- **Botón flotante "volver arriba"** que aparece tras cierto desplazamiento.
- **Integración con WhatsApp** mediante enlaces `wa.me` con mensaje pre-rellenado por producto.
- **Galería visual** con overlays interactivos al pasar el cursor.
- **Sección de testimonios** y prueba social (valoraciones, número de reseñas).
- **Diseño totalmente responsive** con tres puntos de quiebre (1024px, 768px, 480px).
- **Sistema de diseño basado en tokens** (CSS Custom Properties) para una paleta y estilos coherentes.

---

## Tecnologías Utilizadas

| Categoría | Tecnología |
|-----------|------------|
| Estructura | HTML5 semántico |
| Estilos | CSS3 (Flexbox, CSS Grid, Custom Properties, transiciones y `@keyframes`) |
| Interactividad | JavaScript (ES5/Vanilla JS, sin dependencias) |
| API del navegador | `IntersectionObserver`, `Scroll API` |
| Tipografías | Playfair Display, Poppins y Great Vibes (servidas vía Bunny Fonts) |
| Iconografía | Font Awesome 6.5 |
| Conversión | WhatsApp Click-to-Chat (`wa.me`) |

> El proyecto **no requiere instalación de dependencias ni proceso de compilación**: se ejecuta directamente en cualquier navegador moderno.

---

## Arquitectura del Proyecto

El proyecto sigue una arquitectura modular con **separación estricta de responsabilidades** entre estructura, presentación y comportamiento. Tanto el CSS como el JavaScript están divididos por dominio funcional, lo que facilita el mantenimiento y la escalabilidad.

### Capa de estilos (CSS)

Los estilos se organizan siguiendo una jerarquía conceptual de lo general a lo específico, inspirada en metodologías como ITCSS:

- **`variables.css`** — Tokens de diseño: paleta de colores y valores reutilizables (*single source of truth*).
- **`base.css`** — Reset, tipografías globales y reglas base del documento.
- **`components.css`** — Componentes reutilizables y agnósticos a la sección: botones, contenedores, etiquetas y clases de animación.
- **`sections.css`** — Estilos específicos de cada sección de la página.
- **`responsive.css`** — Adaptaciones responsive centralizadas mediante *media queries*.

### Capa de comportamiento (JavaScript)

Cada módulo encapsula una única responsabilidad y se carga de forma ordenada antes del punto de entrada:

- **`preloader.js`** — Control del preloader al terminar la carga.
- **`navbar.js`** — Efecto de scroll de la navbar y lógica del menú móvil.
- **`scroll.js`** — Botón "volver arriba" y scroll suave en anclas.
- **`animations.js`** — `IntersectionObserver` para revelar elementos y efecto parallax.
- **`main.js`** — Punto de entrada reservado para inicializaciones globales.

### Componentes reutilizables identificados

El diseño se apoya en patrones de UI consistentes y reutilizados a lo largo del sitio:

- `section-header` / `section-label` — Encabezado estandarizado para cada sección.
- `btn`, `btn-primary`, `btn-outline`, `btn-small` — Sistema de botones.
- `card` (menú, testimonios, contacto, features) — Patrón de tarjeta repetido.
- `fade-up` / `fade-left` / `fade-right` — Utilidades de animación aplicables a cualquier elemento.

---

## Estructura de Carpetas

```
cafeteria/
├── index.html              # Documento principal (single-page)
├── css/
│   ├── variables.css       # Tokens de diseño (colores, paleta)
│   ├── base.css            # Reset y tipografías base
│   ├── components.css      # Componentes reutilizables
│   ├── sections.css        # Estilos por sección
│   └── responsive.css      # Media queries (1024 / 768 / 480)
├── js/
│   ├── preloader.js        # Lógica del preloader
│   ├── navbar.js           # Navbar y menú móvil
│   ├── scroll.js           # Scroll suave y botón "volver arriba"
│   ├── animations.js       # Animaciones de scroll y parallax
│   └── main.js             # Punto de entrada / inicializaciones globales
└── assets/
    ├── images/             # Recursos de imagen
    ├── icons/              # Iconos del proyecto
    └── fonts/              # Tipografías locales
```

---

## Instalación

El proyecto es 100% estático y no necesita dependencias. Para ejecutarlo en local:

```bash
# 1. Clonar el repositorio
git clone https://github.com/Pages20/cafeteria_crepes.git

# 2. Entrar al directorio
cd cafeteria_crepes
```

A continuación puedes:

- **Opción A — Abrir directamente:** hacer doble clic en `index.html`.
- **Opción B — Servidor local (recomendado):** servir la carpeta para evitar restricciones de origen y simular el entorno real.

```bash
# Con Python
python -m http.server 8000

# Con Node (http-server)
npx http-server
```

Luego visita `http://localhost:8000` en tu navegador.

---

## Uso

1. **Navegación:** usa el menú superior o desplázate libremente; los enlaces aplican scroll suave a cada sección.
2. **Explorar el menú:** revisa los productos destacados con sus precios de referencia.
3. **Realizar un pedido:** cualquier botón **"Pedir"** o **"Hacer Pedido"** abre WhatsApp con un mensaje pre-rellenado según el producto seleccionado.
4. **Contacto:** la sección de contacto muestra números de WhatsApp, horario y disponibilidad de delivery.

### Casos de uso

- Un cliente entra desde el móvil, ve los crepes destacados y pide directamente por WhatsApp en dos toques.
- Un usuario nuevo conoce la historia de la marca y los testimonios antes de decidir su compra.
- Un visitante consulta el horario de atención y la disponibilidad de delivery desde la sección de contacto.

---

## Capturas de Pantalla

> Las siguientes referencias corresponden a las vistas principales del sitio. Para portafolio, se recomienda adjuntar capturas reales en `assets/images/` y enlazarlas aquí.

| Vista | Descripción |
|-------|-------------|
| `hero.png` | Sección principal con propuesta de valor y estadísticas |
| `menu.png` | Tarjetas de productos destacados |
| `about.png` | Historia de la marca |
| `gallery.png` | Galería visual de productos |
| `mobile.png` | Vista responsive en dispositivo móvil |

```
![Hero](assets/images/hero.png)
![Menú](assets/images/menu.png)
![Responsive](assets/images/mobile.png)
```

---

## Mejoras Futuras

- **Localización de recursos:** alojar imágenes y tipografías dentro de `assets/` para eliminar la dependencia de CDNs externos y garantizar disponibilidad offline.
- **SEO y metadatos:** añadir `meta description`, etiquetas Open Graph/Twitter Cards, `favicon` y datos estructurados (`Schema.org` para `Restaurant`).
- **Rendimiento:** aplicar `loading="lazy"` a las imágenes y *throttling* a los manejadores de scroll.
- **Accesibilidad (a11y):** revisar contraste, foco visible y navegación por teclado en el menú móvil.
- **Menú dinámico:** externalizar los productos a un archivo `JSON` para renderizar el catálogo dinámicamente y facilitar su actualización.
- **Formulario de contacto** con validación, como alternativa al canal de WhatsApp.
- **Modo PWA:** *manifest* y *service worker* para instalación y soporte offline.

---

## Competencias Técnicas Demostradas

- **Maquetación web semántica** y estructuración limpia de HTML5.
- **CSS moderno avanzado:** Flexbox, CSS Grid, Custom Properties, animaciones y diseño responsive *mobile-first*.
- **Arquitectura de estilos escalable** con separación por capas y tokens de diseño.
- **JavaScript modular** con responsabilidades aisladas y uso de APIs nativas del navegador (`IntersectionObserver`, `Scroll API`).
- **Diseño UI/UX** orientado a la conversión: jerarquía visual, prueba social y *call-to-action* claros.
- **Optimización del flujo de usuario** mediante integración ligera con WhatsApp en lugar de infraestructura pesada.
- **Buenas prácticas de organización de proyecto** y documentación técnica.

---

## Autor

**Piero Calderón Aguilar**
Ingeniero de Sistemas

---
