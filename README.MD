# 🎵 Festival Música

Sitio web responsive desarrollado como parte del curso **Desarrollo Web Completo**, utilizando HTML5, CSS3, JavaScript y herramientas modernas de automatización frontend.

El proyecto representa la página web de un festival de música e incluye información sobre artistas, escenarios, horarios, galería y ubicación del evento.

## 🚀 Demo

[Disponible en GitHub Pages.](https://cristhianychr.github.io/festivalmusica-frontend/)

## 📸 Vista previa

![Festival Música](./build/img/preview.png)

## 🛠️ Tecnologías utilizadas

### Frontend

* HTML5
* CSS3
* JavaScript
* Sass / SCSS
* Responsive Web Design
* CSS Grid
* Flexbox

### Herramientas de desarrollo

* Node.js
* npm
* Gulp
* Git
* GitHub

### Automatización y optimización

El proyecto utiliza Gulp para automatizar diferentes tareas del flujo de desarrollo frontend:

* Compilación de archivos Sass/SCSS.
* Minificación de JavaScript mediante Terser.
* Procesamiento y optimización de imágenes mediante Sharp.
* Gestión de archivos mediante Glob.
* Observación de cambios durante el desarrollo mediante Gulp Watch.

## 📦 Dependencias de desarrollo

```json
{
  "glob": "^13.0.6",
  "gulp": "^5.0.1",
  "gulp-sass": "^6.0.1",
  "gulp-terser": "^2.1.0",
  "sass": "^1.102.0",
  "sharp": "^0.35.3"
}
```

## ✨ Características

* Diseño responsive para diferentes tamaños de pantalla.
* Secciones informativas sobre el festival.
* Presentación de artistas y escenarios.
* Galería de imágenes.
* Información de horarios y eventos.
* Navegación entre las diferentes secciones del sitio.
* Uso de Sass para una mejor organización y mantenimiento de los estilos.
* Automatización de tareas mediante Gulp.
* Optimización de imágenes.
* Minificación de JavaScript para producción.

## ⚙️ Instalación y ejecución

Clona el repositorio:

```bash
git clone https://github.com/cristhianychr/festivalmusica-frontend.git
```

Ingresa al proyecto:

```bash
cd festivalmusica-frontend
```

Instala las dependencias:

```bash
npm install
```

Ejecuta las tareas de desarrollo:

```bash
npm run dev
```

## 📂 Estructura del proyecto

```text
festivalmusica/
│
├── build/
│   ├── css/
│   ├── img/
│   └── js/
│   
├── src/
│   ├── img/
│   ├── js/
│   └── scss/
│
├── video/
│
├── gulpfile.js
├── index.html
├── package.json
├── package-lock.json
├── .gitignore
└── README.md
```

src/

Contiene los archivos fuente utilizados durante el desarrollo:

Archivos SCSS.
Archivos JavaScript.
Imágenes originales.

build/

Contiene los archivos procesados y generados por las tareas de Gulp:

CSS compilado.
JavaScript procesado/minificado.
Imágenes optimizadas.

video/

Contiene los recursos de vídeo utilizados por el sitio.

## 🎯 Objetivos de aprendizaje

Este proyecto permitió poner en práctica:

* Maquetación web con HTML5.
* Diseño responsive con CSS3.
* Uso de Flexbox y CSS Grid.
* Organización de estilos mediante Sass/SCSS.
* Automatización del flujo de trabajo frontend.
* Optimización de imágenes.
* Minificación de archivos JavaScript.
* Gestión de dependencias con npm.
* Control de versiones con Git y GitHub.

## 👨‍💻 Autor

Cristhian Chanamé

* Estudiante de Ingeniería de Software
* Lima, Perú

## 📄 Licencia

Este proyecto fue desarrollado con fines educativos como parte del proceso de aprendizaje de desarrollo web.
