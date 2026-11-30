# MurciaGram · El Pinterest de la Región de Murcia

Plataforma web de inspiración visual (estilo Pinterest) para promocionar el patrimonio **histórico**, **natural** y **gastronómico** de los municipios de la Región de Murcia. Práctica obligatoria de CSS3.

🔗 **Demo online:** https://pedrinsqi12.github.io/murciagram/

## Características

- **HTML5 semántico**: la página se estructura solo con `<header>`, `<nav>`, `<main>`, `<aside>` y `<footer>`; cada municipio es un `<article>` (sin `<div>`).
- **SEO**: `viewport`, `robots index, follow`, `description`, `canonical` y Open Graph.
- **Mobile-First** con sintaxis de rangos moderna (`width >= 600px`, `width <= 800px`, `width > 800px`):
  - Móvil (< 600px): galería en una columna con Flexbox.
  - Tableta (600–800px): CSS Grid de 2 columnas.
  - Escritorio (> 800px): Grid de página (cabecera, menú lateral fijo, galería Flexbox fluida y pie).
- **Tarjetas** con `border-radius`, `box-shadow`, hover/foco animado con `cubic-bezier` y overlay estilo Pinterest (oscurecimiento, texto, “Me gusta” y enlace a la web oficial).
- **Efecto permanente** “Guardar” sin JavaScript (checkbox + `:checked` + `:has()`).
- **Imágenes adaptables** con `<picture>` (versión móvil de 400px y de escritorio de 1000px) y `loading="lazy"`.
- **`@media print`** que oculta menú y botones, pone fondo blanco y adapta la tipografía al papel.
- Preparado para la fase JavaScript: botón `.BotonMeGusta` con `aria-pressed` y clase `.EsFavorita` (`order: -1`) para mover la tarjeta al principio.

## Estructura

```
murciagram/
├── index.html
├── css/estilos.css
├── assets/
│   ├── raw/   ← fotos originales (sin optimizar)
│   └── img/   ← fotos optimizadas que usa la web (-mobile / -desktop)
├── .vscode/tasks.json
└── README.md
```

## Automatización de imágenes (ImageMagick + VS Code)

Requisito: tener instalado [ImageMagick 7](https://imagemagick.org) (comando `magick`).

Comando manual para una foto:

```bash
magick lorca.jpg -resize 400x lorca-mobile.jpg
magick lorca.jpg -resize 1000x lorca-desktop.jpg
```

Con la tarea de VS Code no hace falta hacerlo una a una:

1. Copia las fotos originales en `assets/raw/` con el nombre del municipio (`lorca.jpg`, `cieza.jpg`…).
2. En VS Code: **Terminal → Ejecutar tarea de compilación** (`Ctrl+Shift+B`) → *Optimizar imágenes (raw → img)*.
3. Por cada foto se generan en `assets/img/`:
   - `nombre-mobile.jpg` → 400px de ancho, calidad 75.
   - `nombre-desktop.jpg` → 1000px de ancho, calidad 82.

Opciones usadas: `-auto-orient` (respeta la orientación de la cámara), `-strip` (borra metadatos EXIF para que pese menos), `-resize '400x>'` (ancho 400px manteniendo la proporción y sin agrandar fotos pequeñas) y `-quality`.
La tarea funciona en Linux/macOS (bash) y en Windows (PowerShell).

## Despliegue

Publicado con **GitHub Pages** (Settings → Pages → Deploy from a branch → `main` / root).

## Créditos

Fotografías de los municipios obtenidas de bancos de imágenes libres (indica aquí la web de origen: Pixabay, Unsplash, Wikimedia Commons…). Versiones optimizadas generadas con ImageMagick. Iconos basados en [Feather Icons](https://feathericons.com) (licencia MIT).
