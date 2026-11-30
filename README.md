# FORM-IC-01 — Arquitectura de microservicios en Netflix

- **Universidad:** Universidad Técnica Estatal de Quevedo
- **Facultad:** Facultad de Ciencias de la Computación y Diseño Digital
- **Carrera:** Software
- **Asignatura:** Aplicaciones Distribuidas
- **Nivel y paralelo:** Séptimo nivel, paralelo B
- **Docente:** Gleiston Guerrero Ulloa, PhD
- **Estudiante:** Washington German Apunte Pazmiño

## Descripción

Investigación individual FORM-IC-01 de la Unidad 2. Analizo en una página el caso de Netflix, que usa una arquitectura de microservicios en producción: qué tenía antes, por qué cambió, qué beneficios y desafíos tuvo, y qué tomaría de este caso para el PFC de mi equipo.

## Estructura del repositorio

| Carpeta o archivo | Contenido |
|---|---|
| `documento/` | Análisis en LaTeX (`FORM-IC-01_Apunte_Washington.tex`), referencias (`referencias.bib`), estilo IEEE (`ieee.bbx`, `ieee.cbx`) y PDF compilado (`FORM-IC-01_Apunte_Washington.pdf`) |
| `capturas/` | Capturas de la fuente principal del caso con mis anotaciones |

## Cómo compilar

- **Compilador:** pdfLaTeX con Biber
- **Archivo principal:** `documento/FORM-IC-01_Apunte_Washington.tex`
- **Dependencias:** TeX Live o MiKTeX con los paquetes `biblatex`, `babel` (español e inglés), `lmodern`, `geometry`, `graphicx`, `titlesec`, `csquotes`, `hyperref` y `xurl`. El estilo IEEE de `biblatex` (versión 1.4g) ya viene incluido en `documento/` (`ieee.bbx` e `ieee.cbx`). MiKTeX instala los paquetes que falten la primera vez que se compila.
- **Importante:** se compila desde la carpeta `documento/`, porque la captura se carga desde `../capturas/`.
- **Orden de comandos** (desde la carpeta `documento/`):

```
pdflatex FORM-IC-01_Apunte_Washington.tex
biber FORM-IC-01_Apunte_Washington
pdflatex FORM-IC-01_Apunte_Washington.tex
pdflatex FORM-IC-01_Apunte_Washington.tex
```
