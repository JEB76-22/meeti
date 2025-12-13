## Meeti 🚀

Proyecto estático para una landing/eventos llamada **Meeti** — una plantilla moderna construida con metodología BEM, SCSS y automatizada con Gulp. Este repositorio contiene los fuentes (SCSS, imágenes).

## Descripción de la aplicación 📝

**Visita el sitio web:** 🌐 [Meeti](https://jeb76-22.github.io/meeti/)


## 📸 Capturas de Pantalla

![Vista Principal](build/img/meeti.png)
![Vista Principal](build/img/meeti2.png)
![Vista Principal](build/img/meeti3.png)
![Vista Principal](build/img/meeti4.png)
![Vista Móvil](build/img/meeti5.png)
![Vista Móvil](build/img/meeti6.png)
![Vista Móvil](build/img/meeti7.png)


Meeti es una plantilla front-end estática pensada para sitios de eventos o comunidades. Ofrece una estructura modular de estilos, imágenes optimizadas y un flujo de trabajo con Gulp para compilar y optimizar activos (CSS e imágenes).

## Funcionalidad ✅

- 🎯 Estructura modular de SCSS (BEM y carpetas por componentes) para mantener estilos escalables.
- 🔧 Compilación de SCSS a CSS con sourcemaps para desarrollo.
- ♻️ Autoprefixer para compatibilidad con navegadores indicados en `browserslist`.
- 🗜️ Minificación de CSS para producción.
- 🖼️ Optimización y generación de formatos de imagen modernos (AVIF/WebP) y compresión de imágenes.
- 📦 Carpeta `build/` con el sitio listo para desplegar.

## Rendimiento ⚡

El proyecto incluye tareas y dependencias orientadas a rendimiento:

- ⚡ Conversión y compresión de imágenes (AVIF/WebP + minificación).
- 🗜️ Minificación de CSS mediante `cssnano`.
- ♻️ Uso de `autoprefixer` para evitar reglas redundantes en CSS.

Estas optimizaciones reducen el tamaño de los activos y mejoran los tiempos de carga en dispositivos móviles y escritorio. Para medir rendimiento real, se recomienda usar Lighthouse o PageSpeed Insights sobre la carpeta `build/` servida por un servidor estático.

## Tecnologías utilizadas 🛠️

- 🌐 HTML estático
- 🎨 SCSS (Sass) organizado por módulos
- 🧰 Gulp 4 para tareas (compilación, optimización de imágenes, minificación)
- 🔁 PostCSS + Autoprefixer
- 📦 Plugins relevantes (listados en `package.json` como dependencias de desarrollo):
  - gulp
  - gulp-sass
  - gulp-sourcemaps
  - gulp-postcss
  - autoprefixer
  - cssnano
  - gulp-imagemin
  - gulp-webp
  - gulp-avif

## Estructura del proyecto (resumen) 🗂️

- `src/` - código fuente
  - `scss/` - estilos (base, ui, componentes)
  - `img/` - imágenes originales
- `build/` - salida procesada (CSS, imágenes optimizadas)
- `meeti.html`, `index.html` - páginas de ejemplo
- `gulpfile.js` - tareas de build
- `package.json` - dependencias y scripts

## Instalación y uso (PowerShell) 🖥️

1. Instala dependencias:

```powershell
npm install
```

2. Ejecutar entorno de desarrollo (observa `package.json` — script `dev` ejecuta `gulp`):

```powershell
npm run dev
```

3. Generar la versión de producción (dependiendo del `gulpfile.js` del proyecto, ejecutar la tarea de build). Si el `gulpfile.js` define una tarea `build`, puedes ejecutarla con:

```powershell
gulp build
```

Si no existe la tarea `build` explícita, revisa `gulpfile.js` para conocer las tareas disponibles.

## Cómo contribuir 🤝

- Abrir un issue para proponer cambios o corregir problemas.
- Crear una rama con tu mejora: `feature/tu-mejora`.
- Enviar un pull request describiendo los cambios realizados.

## Autor 👤

📞 Contacto
Para más información sobre el proyecto o servicios de desarrollo web:

Proyecto: Meeti
Desarrollador: JEB$DEV de Javier Berchtold
Repositorios: https://github.com/JEB76-22?tab=repositories
Correo: j.e.b.inter@gmail.com
Tecnologías: HTML5, CSS3, SASS, JavaScript, Gulp

## Licencia 📄

Este proyecto usa la licencia ISC (ver `package.json`).


