```markdown
# Infografía Interactiva — Control Sanitario en el Cultivo de Truchas

Infografía web de datos estadísticos sobre control sanitario en la crianza de truchas, con 6 tipos de gráficos SVG animados y 8 paneles interactivos. Diseñada por **Luana Nathaly Fuentes Rojas** con base en la fuente académica de Llerena Daza (2012).

---

## Vista Previa

La infografía presenta 8 tarjetas de datos que ocultan su contenido estadístico hasta que el usuario interactúa (hover o toque):

| Tarjeta | Tipo de Gráfico | Contenido |
|---|---|---|
| Desinfección de Ovas | Stat boxes + checklist | Concentración yodada, tiempo de exposición |
| Enfermedades Virales | **Gráfico de Barras** | Mortalidad por NPI, NHI, SHV |
| Enfermedades de Hongos | **Gráfico Circular (Donut)** | Proporción saprolegniosis vs ictiofonus |
| Chilodoneliasis | **Gráfico de Líneas** | Tasa de reproducción vs temperatura |
| Desinfección de Jaulas | **Diagrama de Dispersión** | Frecuencia de limpieza vs nivel de algas |
| Control del Alimento | **Histograma** | Frecuencia mensual de registros |
| Calidad del Agua | **Boxplot** | Distribución de OD, pH y temperatura |
| Calidad de Ingredientes | Lista numerada | 4 requisitos normativos |

---

## Tecnologías Utilizadas

| Tecnología | Rol en el proyecto |
|---|---|
| **HTML5 semántico** | Estructura con `<article>`, `<header>`, `<main>`, `<footer>`, atributos ARIA |
| **CSS Puro (Vanilla CSS)** | Sin frameworks. Variables CSS custom properties, Grid, Flexbox, animaciones `@keyframes`, pseudo-elementos `::before` / `::after` |
| **SVG inline** | Los 6 gráficos (barras, donut, líneas, dispersión, histograma, boxplot) + 8 iconos temáticos dibujados manualmente |
| **JavaScript (Vanilla)** | Toggle de tarjetas por clic/toque, soporte de teclado, animación coordinada de gráficos |
| **Google Fonts** | DM Serif Display (títulos) + DM Sans (cuerpo) |

### Sin dependencias externas

No se utiliza ningún framework CSS (Tailwind, Bootstrap), librería de gráficos (Chart.js, D3), ni bundler. Todo funciona con un único archivo HTML.

---

## Efectos CSS Implementados

| Efecto | Técnica | Dónde se aplica |
|---|---|---|
| **Tarjeta holográfica** | `::before` con gradiente que se desplaza al hover | `.card-shine::before` |
| **Borde animado con gradiente** | `@keyframes glowSlide` moviendo `background-position` en 300% | `.card-glow` |
| **Rotación 3D** | `perspective` en el grid + `rotateX/rotateY` en hover | `.card.on` |
| **Sombra interior (efecto #39)** | `box-shadow: inset` combinada con `transform` | `.card.on` |
| **Crecimiento al hover (efecto #15)** | `transform: scale(1.025)` con misma altura por `align-self: stretch` | `.card.on` |
| **Barras que crecen desde abajo** | `scaleY(0)` → `scaleY(1)` con `transform-origin: bottom` | `.bar-rect`, `.hist-rect` |
| **Línea que se dibuja** | `stroke-dasharray` + `stroke-dashoffset` animado | `.line-path` |
| **Puntos que aparecen escalando** | `scale(0)` → `scale(1)` con delays escalonados | `.line-dot`, `.dot-sc` |
| **Donut que se llena** | `stroke-dashoffset` animado en segmentos circulares | `.donut-seg` |
| **Boxplot que aparece por capas** | `opacity: 0` → `1` con delays por elemento | `.bp-el` |
| **Orbes de fondo flotantes** | `@keyframes` con `translate` y `scale` | `.bg-orb` |

---

## Estructura del Proyecto

```
infografia-truchas/
│
├── index.html              ← Archivo principal (autocontenido)
│
├── css/
│   └── styles.css          ← Estilos separados (opcional, ver abajo)
│
├── js/
│   └── main.js             ← Lógica separada (opcional, ver abajo)
│
├── data/
│   ├── trucha-datos.json   ← Datos estadísticos externos (preparado, no requerido)
│   └── trucha-datos.csv    ← Datos en formato CSV (preparado, no requerido)
│
└── README.md               ← Este archivo
```

### Versión autocontenido (actual)

El archivo `index.html` incluye todo el CSS dentro de `<style>` y todo el JavaScript dentro de `<script defer>`. Funciona abriéndolo directamente en cualquier navegador sin servidor.

### Versión modular (opcional)

Si se desea separar en archivos independientes para mantenimiento:

1. Extraer el contenido de `<style>` a `css/styles.css`
2. Extraer el contenido de `<script>` a `js/main.js`
3. En `index.html`, reemplazar:

```html
<!-- Reemplazar <style>...</style> por: -->
<link rel="stylesheet" href="./css/styles.css">

<!-- Reemplazar <script defer>...</script> por: -->
<script defer src="./js/main.js"></script>
```

El atributo `defer` garantiza que el script no bloquee el renderizado.

---

## Cómo Visualizar Localmente

### Opción 1: Doble clic (la más simple)

1. Descargar `index.html`
2. Hacer doble clic sobre el archivo
3. Se abre en el navegador predeterminado

> Funciona en Chrome, Firefox, Edge y Safari. No requiere conexión a internet (las fuentes Google Fonts se cargan con fallback a `system-ui` si no hay conexión).

### Opción 2: Servidor local con Python

```bash
# Navegar a la carpeta del proyecto
cd infografia-truchas

# Python 3
python -m http.server 8080

# Python 2 (legado)
python -m SimpleHTTPServer 8080
```

Luego abrir `http://localhost:8080` en el navegador.

### Opción 3: Servidor local con Node.js

```bash
# Si tiene npx disponible (viene con Node.js)
npx serve .

# O instalar globalmente
npm install -g serve
serve .
```

### Opción 4: VS Code Live Server

1. Abrir la carpeta en Visual Studio Code
2. Instalar la extensión "Live Server"
3. Clic derecho en `index.html` → "Open with Live Server"
4. Se abre en `http://127.0.0.1:5500` con recarga automática

---

## Comportamiento Responsive

| Ancho de pantalla | Columnas | Comportamiento |
|---|---|---|
| < 620px | 1 | Móvil: las tarjetas ocupan todo el ancho, el toque activa el toggle |
| 620px – 979px | 2 | Tablet vertical: dos columnas |
| 980px – 1379px | 3 | Tablet horizontal / laptop pequeño |
| ≥ 1380px | 4 | Desktop: cuatro columnas, máxima expresión visual |

---

## Accesibilidad

- Cada tarjeta tiene `tabindex="0"`, `role="button"` y `aria-expanded`
- Navegación completa por teclado con **Enter** o **Espacio**
- Se respeta `prefers-reduced-motion: reduce` desactivando todas las animaciones
- Contraste de colores verificado para texto sobre fondos claros y oscuros
- Los gráficos SVG incluyen etiquetas `<text>` descriptivas

---

## Paleta de Colores

| Rol | HEX | Uso |
|---|---|---|
| Principal | `#023E8A` | Encabezados, íconos, ejes de gráficos |
| Secundario | `#48CAE4` | Fondos de tablas, hovers, elementos de agua |
| Acento | `#70E000` | Viñetas, badges de éxito, datos positivos |
| Peligro | `#E63946` | Alertas, mortalidad, zonas de riesgo en gráficos |

---

## Datos Externos (Preparado, No Requerido)

El JavaScript incluye funciones `fetch()` comentadas listas para conectarse a archivos JSON o CSV externos. Para activar:

1. Crear `data/trucha-datos.json` con la estructura deseada
2. Descomentar el bloque `loadExternalData()` en el script
3. Servir desde un servidor local (requerido por CORS para fetch)

---

## Fuente Académica

> Llerena Daza, T. E. (2012). *Asistencia técnica dirigida en control sanitario en la crianza de truchas.* UNALM – Oficina Académica de Extensión y Proyección Social / Agrobanco, Huando, Huancavelica.

---

## Autora del Diseño

**Luana Nathaly Fuentes Rojas**

---

## Licencia

Este proyecto es de uso educativo y académico. Los datos provienen de una fuente pública universitaria. El código puede ser adaptado y reutilizado citando la fuente original y la autora del diseño.
```