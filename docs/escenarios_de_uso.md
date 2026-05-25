# Escenarios de uso

Un escenario de uso describe una situación real en la que una persona interactúa con la página web.

## Escenario 1. Registro exitoso
**Actor:** Estudiante de la vereda.  
**Situación:** Quiere inscribirse al taller de tecnología rural.  
**Acciones:**
1. Abre la página.
2. Lee los talleres disponibles.
3. Completa el formulario con datos válidos.
4. Selecciona un taller.
5. Envía el formulario.

**Resultado esperado:**  
La página muestra un mensaje de confirmación y no aparecen errores.

## Escenario 2. Usuario menor de edad permitida
**Actor:** Niño interesado en el taller.  
**Situación:** Intenta registrarse con 10 años.  
**Acciones:**
1. Escribe nombre.
2. Escribe edad 10.
3. Escribe un teléfono válido.
4. Selecciona un taller.
5. Envía el formulario.

**Resultado esperado:**  
El sistema no permite el registro y muestra que la edad debe ser mayor o igual a 13 años.

## Escenario 3. Teléfono incompleto
**Actor:** Acudiente que registra a un estudiante.  
**Situación:** Digita un número de contacto incompleto.  
**Acciones:**
1. Completa nombre y edad.
2. Digita un teléfono con menos de 10 dígitos.
3. Selecciona un taller.
4. Envía el formulario.

**Resultado esperado:**  
El sistema solicita corregir el número de contacto.

## Escenario 4. Teléfono con más de 10 dígitos
**Actor:** Estudiante que se equivoca digitando el contacto.  
**Situación:** Escribe un teléfono con 11 o más dígitos.  
**Acciones:**
1. Completa todos los campos.
2. Escribe un número de contacto con más de 10 dígitos.
3. Envía el formulario.

**Resultado esperado:**  
El sistema no permite el envío y muestra que el teléfono debe tener exactamente 10 dígitos.

## Escenario 5. Formulario vacío
**Actor:** Usuario que hace clic en enviar sin llenar datos.  
**Acciones:**
1. Abre la página.
2. Presiona el botón “Enviar inscripción”.

**Resultado esperado:**  
El sistema muestra mensajes de error en los campos obligatorios.

## Escenario 6. Botón limpiar
**Actor:** Usuario que quiere borrar la información escrita.  
**Acciones:**
1. Completa varios campos.
2. Genera algún error.
3. Presiona el botón “Limpiar”.

**Resultado esperado:**  
Se borran los campos, los errores y los mensajes de resultado.

## Escenario 7. Uso desde celular
**Actor:** Habitante de la vereda usando un celular.  
**Acciones:**
1. Abre la página desde vista móvil o usando las herramientas de inspección.
2. Navega por el menú.
3. Completa el formulario.

**Resultado esperado:**  
La página se adapta al tamaño de pantalla y los campos son fáciles de leer y usar.
