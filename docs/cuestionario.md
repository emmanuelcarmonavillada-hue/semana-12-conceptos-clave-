# Cuestionario de cierre

Responde después de ejecutar las pruebas.

## Preguntas de selección múltiple

1. ¿Qué es un caso de prueba?
   - A. Una decoración visual de la página.
   - B. Un conjunto de pasos para verificar una funcionalidad.
   - C. Un archivo CSS.
   - D. Un error de JavaScript.

2. ¿Qué elemento debe tener un caso de prueba?
   - A. Resultado esperado.
   - B. Tipo de letra.
   - C. Nombre del computador.
   - D. Color favorito del usuario.

3. ¿Para qué sirve un escenario de uso?
   - A. Para borrar el proyecto.
   - B. Para representar una situación real de interacción del usuario.
   - C. Para cambiar únicamente los colores.
   - D. Para evitar escribir código.

4. Si el resultado obtenido no coincide con el resultado esperado, el estado de la prueba debe ser:
   - A. Aprobado.
   - B. Fallido.
   - C. Finalizado sin revisar.
   - D. No aplica.

5. ¿Qué herramienta del navegador ayuda a identificar errores de JavaScript?
   - A. Consola.
   - B. Historial.
   - C. Favoritos.
   - D. Descargas.

6. ¿Qué se debe probar en un formulario web?
   - A. Solo los colores.
   - B. Campos obligatorios, datos válidos, datos inválidos y mensajes.
   - C. Solo el título de la página.
   - D. Solo el tamaño del logo.

7. ¿Qué significa verificar interacción?
   - A. Comprobar que los elementos respondan a acciones del usuario.
   - B. Escribir muchas líneas de texto.
   - C. Cambiar el nombre del archivo.
   - D. Cerrar el navegador.

8. ¿Por qué es importante documentar errores?
   - A. Para olvidar lo ocurrido.
   - B. Para registrar hallazgos, soluciones y evidencias.
   - C. Para evitar corregirlos.
   - D. Para eliminar el proyecto.

## Preguntas abiertas

9. Describe un error que encontraste en la página y explica cómo lo detectaste.

10. ¿Qué caso de prueba consideras más importante para esta página? Justifica tu respuesta.

## Respuestas sugeridas para selección múltiple
1-B, 2-A, 3-B, 4-B, 5-A, 6-B, 7-A, 8-B.

## Mis respuestas

1. B
2. A
3. B
4. B
5. A
6. B
7. A
8. B

9. Error encontrado: la validación de edad permitía menores de 13 años porque el condicional usaba un umbral incorrecto. Cómo lo detecté: se probó el caso con edad 10 y la página no mostraba el error esperado; además la revisión del código mostró el condicional erróneo. Solución: corregir la condición para exigir edad >= 13 en `src/app.js`.

10. Caso más importante: la validación del formulario completo (CP-08 Envío correcto). Justificación: asegura que todos los campos obligatorios y las reglas (edad mínima, teléfono de 10 dígitos, selección de taller) funcionen en conjunto; si esto falla, el sistema puede aceptar inscripciones inválidas o bloquear usuarios válidos.
