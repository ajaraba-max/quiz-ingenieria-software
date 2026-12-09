# Quiz · Ingeniería de Software

Quiz interactivo para estudiar la materia, basado en las presentaciones de clase y la Guía Scrum 2020.

Versión web: https://ajaraba-max.github.io/quiz-ingenieria-software/

- Opción múltiple, verdadero/falso y selección múltiple, algunas con figuras (esquema preconceptual, BPMN, casos de uso).
- Filtros por tema y por dificultad (Básico, Intermedio, Avanzado), y número de preguntas a elección.
- Al fallar, explica por qué tu opción es incorrecta (y qué faltó en selección múltiple) y por qué la correcta sí lo es.
- Historial guardado en el navegador para repasar las preguntas falladas.
- Flashcards por tema (`flashcards.js`) con progreso de "me la sé / no me la sé".
- Galería de notación (`notacion.js`): cómo se ve cada elemento del esquema preconceptual, modelo del dominio, diagrama de procesos, BPMN y casos de uso.
- `quiz-un-solo-archivo.html` funciona sin internet: descárgalo y ábrelo en el navegador.

## Cómo agregar preguntas

Las preguntas están en `preguntas.js`; el formato está documentado al inicio del archivo. Agrega las nuevas al final de cada tema, porque el historial usa la posición de cada pregunta.
