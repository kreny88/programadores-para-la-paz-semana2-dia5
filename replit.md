# Programadores para la Paz – Semana 2 Día 5

## Project Overview
Static HTML/CSS site for the "Formulario Participa" educational activity. Contains an accessible community participation form along with accessibility checklist and reflection text files inside `semana2/`.

## Tech Stack
- Plain HTML and CSS (no build step, no JS framework, no backend).

## Project Layout
- `semana2/index.html` – Main form page.
- `semana2/styles.css` – Stylesheet for the form.
- `semana2/checklist-accesibilidad.txt` – Accessibility checklist.
- `semana2/reflexion-verificacion.txt` – Responsible verification reflection.
- `instrucciones/` – Activity guide.
- `README.md` – Activity description and Git workflow instructions.

## Replit Setup
- Workflow `Start application` serves the static `semana2/` folder using Python's built-in HTTP server on `0.0.0.0:5000`.
  - Command: `python3 -m http.server 5000 --bind 0.0.0.0 --directory semana2`
- Deployment is configured as `autoscale` running the same static server command.
