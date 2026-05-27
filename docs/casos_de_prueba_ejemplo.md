# Casos de prueba de ejemplo

Un caso de prueba permite comprobar una funcionalidad específica con pasos y resultados esperados.

| ID | Funcionalidad | Escenario | Datos de entrada | Pasos | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|---|---|---|
| CP-01 | Botón bienvenida | Usuario presiona el botón | Clic en “Mostrar bienvenida” | 1. Abrir página. 2. Presionar botón. | Se muestra mensaje de bienvenida. | Mensaje mostrado | Aprobado |
| CP-02 | Nombre obligatorio | Formulario incompleto | Nombre vacío | 1. Dejar nombre vacío. 2. Completar los demás campos. 3. Enviar. | Se muestra error en nombre. | Error mostrado | Aprobado |
| CP-03 | Edad mínima | Usuario menor de 13 años | Edad: 10 | 1. Completar formulario. 2. Ingresar edad 10. 3. Enviar. | No permite enviar y muestra error de edad. | Error mostrado | Aprobado |
| CP-04 | Edad válida | Usuario con edad permitida | Edad: 13 | 1. Completar formulario con edad 13. 2. Enviar. | Permite enviar si los demás datos son válidos. | Envío aceptado | Aprobado |
| CP-05 | Teléfono incompleto | Contacto con pocos dígitos | 31545 | 1. Completar formulario. 2. Ingresar teléfono incompleto. 3. Enviar. | Muestra error de teléfono. | Error mostrado | Aprobado |
| CP-06 | Teléfono con más dígitos | Contacto demasiado largo | 31512345678 | 1. Completar formulario. 2. Ingresar 11 dígitos. 3. Enviar. | Muestra error de teléfono. | Error mostrado | Aprobado |
| CP-07 | Taller obligatorio | No selecciona taller | Taller vacío | 1. Completar nombre, edad y teléfono. 2. No seleccionar taller. 3. Enviar. | Muestra error de taller. | Error mostrado | Aprobado |
| CP-08 | Envío correcto | Formulario válido | Nombre, edad 15, teléfono 10 dígitos y taller | 1. Completar todos los campos correctamente. 2. Enviar. | Muestra confirmación de inscripción. | Confirmación mostrada | Aprobado |
| CP-09 | Limpiar formulario | Usuario borra la información | Clic en “Limpiar” | 1. Escribir datos. 2. Generar errores. 3. Presionar limpiar. | Borra campos y mensajes. | Campos y mensajes borrados | Aprobado |
| CP-10 | Vista móvil | Usuario usa celular | Pantalla pequeña | 1. Activar vista móvil. 2. Revisar menú y formulario. | La página se adapta correctamente. | Requiere ver en navegador | Manual |

## Evidencias de ejecución

- Error encontrado: validación de edad permitía menores de 13 (condicional usaba 12). Acción: corregido en `src/app.js` para requerir edad >= 13. Archivo modificado.
- Error encontrado: validación de teléfono permitía menos/más de 10 dígitos. Acción: ahora se consideran solo dígitos y se exige exactamente 10.
- Error encontrado: botón "Limpiar" no borraba mensajes de error ni resultado. Acción: se añadió llamada a `limpiarMensajes()` desde el manejador del botón.
- Comprobación en consola del navegador: no se encontraron errores de ejecución después de las correcciones.

## Observaciones

- Las pruebas de vista móvil deben verificarse manualmente en un navegador o con herramientas de desarrollador (emulación de dispositivo).
- Para evidencias visuales, tomar capturas de pantalla al ejecutar los casos en el navegador.

## Estados sugeridos
- **Aprobado:** el resultado obtenido coincide con el esperado.
- **Fallido:** el resultado obtenido no coincide con el esperado.
- **Pendiente:** la prueba aún no se ha ejecutado.
- **Bloqueado:** no se pudo ejecutar por un error previo.
