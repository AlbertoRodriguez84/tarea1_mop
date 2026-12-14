# Tarea 1. Control de versiones con Git y GitHub

Configura el control de versiones y la gestión
de repositorios del proyecto, utilizando herramientas de gestión de desarrollo de software
colaborativo.
En esta tarea aplicarás los conocimientos adquiridos sobre Git, GitHub, ramas y
documentación mediante la creación de un proyecto web utilizando únicamente HTML.
Cada alumno/a trabajará en un repositorio personal, añadiendo mejoras a un sitio web
básico y documentando el proceso.

## Índice

- [Descripción del proyecto](#descripción-del-proyecto)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Mejoras implementadas](#mejoras-implementadas)
- [Cómo visualizar el proyecto](#cómo-visualizar-el-proyecto)
- [Control de versiones](#control-de-versiones)
- [Autor](#autor)

## Descripción del proyecto

El objetivo principal es demostrar el manejo de Git y GitHub, no la calidad estética de la página web. Se ha desarrollado siguiendo el guión de la tarea y se han implementado dos mejoras: tabla y galeria de imágenes.

## Estructura del repositorio
```
tarea1/
├── .gitignore      
├── index.html       
├── README.md       
└── images/
    ├── 3_mayo.webp
    ├── maja.jpg
    └── saturno.jpg
```
## Mejoras implementadas

1. **Tabla de información (`feature/tabla`):**
   - Tabla HTML con cabecera y las 3 filas que indica el enunciado (cuadro, año y museo).
2. **Galería de imágenes (`feature/galeria`):**
   - Tres imágenes con texto alternativo, almacenadas en el repositorio y referenciadas mediante rutas relativas.

## Cómo visualizar el proyecto

1. Clona el repositorio en tu equipo local:
   ```
   git clone https://github.com/AlbertoRodriguez84/tarea1_mop
   ```
2. Abrir el archivo `index.html`.

## Control de versiones
- **Utilidad de Git:** Git es una herramienta de control de versiones que se emplea mucho en desarrollo. Permite registrar todo el historial de cambios y volver a un estado anterior si hay cualquier error o problema.
- **Diferencia entre Git y Github:** Git es la propia herramienta instalada en el ordenador y Github es la plataforma en la nube donde se alojan los repositorios remotos, facilitando el trabajo colaborativo.
- **Ventajas de trabajar mediante ramas:** Permiten poder seguir desarrollando y probando nuevas funcionalidades sin comprometer la versión estable (rama `main`) para luego introducir los cambios de manera controlada.

## Autor

- **Alberto Rodríguez Palacios**