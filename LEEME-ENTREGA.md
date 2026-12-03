# Portafolio plantilla con robot revisor

## Personalización pendiente
- Reemplaza **Tu Nombre** y la frase de presentación en `index.html`.
- Completa las secciones Sobre mí, Habilidades, Proyectos y Contacto según los issues de tu curso.
- Cambia los colores en `style.css` si quieres personalizar el diseño.

## Robot revisor de HTML
El workflow `.github/workflows/revisar.yml` ejecuta `html-validate` en cada Pull Request y cada push a `main`.

## Entrega de la actividad
La actividad pide entregar:
1. El enlace del Pull Request del robot, ya unido (merged) y con el check verde.
2. Una captura real de la ejecución del Reto 1 en rojo, con el error visible.

Pasos en GitHub:
1. Sube estos archivos al repositorio de tu portafolio.
2. Crea una rama, agrega el workflow y abre un Pull Request hacia `main`.
3. Confirma que el check del robot termine en verde y une (merge) el Pull Request.
4. Para la evidencia del Reto 1, reproduce el error indicado por la guía en una rama/PR de práctica, abre el detalle de la ejecución roja y toma una captura que muestre el mensaje. Luego corrige el error para que el `main` quede aprobado.
5. Pega el enlace del PR unido y adjunta la captura real en la tarea de Classroom.

No incluyas una captura simulada: la evidencia debe ser la ejecución real de GitHub Actions de tu repositorio.
