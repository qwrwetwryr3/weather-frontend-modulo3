# App del clima – Módulo 3

## 🌦️ Descripción
Aplicación de clima que muestra el estado actual de distintos lugares mediante **cards responsivas**.  
La temática elegida incluye ciudades internacionales como Santiago, Nueva York, Tokio, París, Buenos Aires, entre otras.

## 🎨 Metodología de estilos
Se utilizó la metodología **BEM** para organizar los estilos de forma clara y mantenible.  
Ejemplo de clases:
- `.place-card`
- `.place-card__name`
- `.place-card__temp`
- `.place-card--sunny`

## 🧩 Estructura SASS
La estructura de carpetas sigue una modularización básica:

/scss /base/_variables.scss # Colores, tipografías, espaciados 
/utils/_mixins.scss # Mixins reutilizables 
/layout/_layout.scss # Layout general de la app 
/components/_place-card.scss # Estilos de las tarjetas de clima 
main.scss # Archivo maestro que importa los parciales 
/dist/css/main.css # CSS compilado final


## 🚀 Tecnologías
- HTML5
- SASS (compilado a CSS)
- Bootstrap 5
- Git/GitHub para control de versiones

## 📦 Entregables
El proyecto comprimido en `.zip` incluye:
- Archivos HTML
- Carpeta `/scss` y CSS compilado en `/dist/css`
- Carpeta de recursos (imágenes, íconos)

## 🔗 Repositorio
[Repositorio público en GitHub](https://github.com/qwrwetwryr3/weather-frontend-modulo3)
