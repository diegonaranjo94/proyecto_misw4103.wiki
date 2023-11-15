| Funcionalidades |
|-----------------|
| Hacer Login     |
| Editar Post     |
| Eliminar Post   |
| Crear Post   |

---
## Escenario: Hacer Login con credenciales correctas
- **Dado** que ingreso a la pagina de login del portal de admin de Ghost
- **Y** ingreso un email valido
- **Y** ingreso una contraseña valida
- **Y** hago clic en el botón de login
- **Entonces** debería ingresar al dashboard de adminde Ghost
- **Y** el URL debe coincidir con el dashboard de un usuario valido

### Descripción
Este escenario prueba la capacidad de Ghost de no permitir el acceso al portal de administrador con un usuario invalidoo

---

## Escenario: Hacer Login con usuario incorrecto
- **Dado** que ingreso a la pagina de login del portal de admin de Ghost
- **Y** ingreso un email no registrado
- **Y** ingreso una contraseña valida
- **Y** hago clic en el botón de login
- **Entonces** debería ingresar al dashboard de adminde Ghost
- **Y** el URL no debe cambiar

### Descripción
Este escenario prueba la capacidad de ghost de identificar los usuarios validos y no permitir el ingreso 

---

## Escenario: Hacer Login con contraseña incorrectas
- **Dado** que ingreso a la pagina de login del portal de admin de Ghost
- **Y** ingreso un email valido
- **Y** ingreso una contraseña incorrecta
- **Y** hago clic en el botón de login
- **Entonces** debería ingresar al dashboard de adminde Ghost
- **Y** el URL no debe cambiar

### Descripción
Este escenario prueba la capacidad de ghost de identificar los usuarios validos y no permitir el ingreso al portal de administracion si se da una contraseña incorrecta

---

## Escenario: Intentar hacer login con usuarios y contraseñas incorrectas
- **Dado** que ingreso a la pagina de login del portal de admin de Ghost
- **Y** ingreso un email no valido
- **Y** ingreso una contraseña incorrecta
- **Y** hago clic en el botón de login
- **Entonces** debería ingresar al dashboard de adminde Ghost
- **Y** el URL no debe cambiar

### Descripción
Este escenario prueba la capacidad de ghost de identificar los usuarios no validos y contraseñas no validas y no permitir el acceso a un usuario

---

## Escenario: Editar una publicación existente solo con el título cambiado
- **Dado** que ingreso a Ghost
- **Y** hay una publicación existente que está publicada
- **Cuando** navego a la página de edición de la publicación
- **Y** actualizo el título a un valor nuevo
- **Y** hago clic en el botón de actualización
- **Entonces** debería ver un mensaje de confirmación
- **Y** el título de la publicación debería ser el valor nuevo

### Descripción
Este escenario prueba la capacidad de editar una publicación existente en Ghost cambiando solo el título. Verifica que el título actualizado, se refleje en la publicación después de la edición.

---

## Escenario: Editar una publicación con solo el contenido cambiado
- **Dado** que ingreso a Ghost
- **Y** hay una publicación existente que está publicada
- **Cuando** navego a la página de edición de la publicación
- **Y** actualizo el contenido a un valor nuevo
- **Y** hago clic en el botón de actualización
- **Entonces** debería ver un mensaje de confirmación
- **Y** el contenido de la publicación debería ser el valor nuevo

### Descripción
Este escenario verifica la funcionalidad de editar una publicación cambiando solo el contenido. Asegura que el contenido actualizado, se guarde y muestre correctamente.

---

## Escenario: Editar una publicación con título y contenido cambiados
- **Dado** que ingreso a Ghost
- **Y** hay una publicación existente que está publicada
- **Cuando** navego a la página de edición de la publicación
- **Y** actualizo el título a un valor nuevo
- **Y** actualizo el contenido a un valor nuevo
- **Y** hago clic en el botón de actualización
- **Entonces** debería ver un mensaje de confirmación
- **Y** el título de la publicación debería ser el valor nuevo
- **Y** el contenido de la publicación debería ser el valor nuevo

### Descripción
Este escenario prueba la capacidad de editar simultáneamente el título y el contenido de una publicación. Asegura que tanto el título como el contenido actualizados, se reflejen según lo esperado.

---

## Escenario: Editar una publicación manteniendo el título y el contenido originales sin cambios
- **Dado** que ingreso a Ghost
- **Y** hay una publicación existente que está publicada
- **Cuando** navego a la página de edición de la publicación
- **Y** no realizo cambios
- **Entonces** el botón de actualización debería estar deshabilitado
- **Y** el título de la publicación debería permanecer igual al valor original
- **Y** el contenido de la publicación debería permanecer igual al valor original

### Descripción
Este escenario verifica que la interfaz de edición se comporte correctamente cuando no se realizan cambios. Comprueba que el botón de actualización esté deshabilitado y que tanto el título como el contenido originales permanezcan sin cambios.

---

## Escenario: Editar una publicación y luego revertir los cambios
- **Dado** que ingreso a Ghost
- **Y** hay una publicación existente que está publicada
- **Cuando** navego a la página de edición de la publicación
- **Y** actualizo el título a un valor nuevo
- **Y** actualizo el contenido a un valor nuevo
- **Y** hago clic en el botón de abandonar
- **Entonces** el título de la publicación debería permanecer igual al valor original
- **Y** el contenido de la publicación debería permanecer igual al valor original

### Descripción
Este escenario prueba la capacidad de revertir los cambios realizados durante el proceso de edición. Asegura que si el usuario decide abandonar sin guardar, se conserven tanto el título como el contenido originales.

---

## Escenario: Eliminar un Post
- **Dado** que hago login en ghost
- **Y** navego hasta el primer post existente
- **Y** ingreso a este post
- **Y** abro la ventana de configuracion
- **Y** doy click en boton "delete post"
- **Entonces** se agre un pop up de confirmaciòn
- **Y** doy click en boton "delete"
- **Entonces** vuelvo a la pagina del listado de posts

### Descripción
Este escenario prueba la capacidad de Ghost de eliminar un post

---

## Escenario: Cancelar la eliminaciòn de un post
- **Dado** que hago login en ghost
- **Y** navego hasta el primer post existente
- **Y** ingreso a este post
- **Y** abro la ventana de configuracion
- **Y** doy click en boton "delete post"
- **Entonces** se agre un pop up de confirmaciòn
- **Y** doy click en boton "cancelar"
- **Entonces** vuelvo al post al que ingrese originalmente

### Descripción
Este escenario prueba la capacidad de Ghost de retroalimentar al usuario para confirmar la eliminaciòn de un post y poder cancelar este proceso.

---

## Escenario: Intentar a crear un post sin título ni cuerpo
- **Dado** que hago login en ghost
- **Y** hago click en nuevo post
- **Y** hago click título del post
- **Y** hago click en el cuerpo del post
- **Entonces** verifico que el botón de publicar post no se pueda utilizar

### Descripción
Este escenario sirve para validar si es permitido crear un post sin título ni cuerpo.

---

## Escenario: Intentar a crear un post con un botón de redirección
- **Dado** que hago login en ghost
- **Y** hago click en nuevo post
- **Y** hago click título del post
- **Y** hago escribo el título del post
- **Y** hago click en el cuerpo del post
- **Y** hago click en el botón de más
- **Y** hago click en la opción de botón
- **Y** lleno los campos requeridos de botón
- **Y** hago click en publicar post
- **Entonces** verifico que el post creado tenga el botón de redirección

### Descripción
Este escenario sirve para validar si es permitido crear un post con un botón de redirección.

---

## Escenario: Intentar a crear un post con contenido HMTL
- **Dado** que hago login en ghost
- **Y** hago click en nuevo post
- **Y** hago click título del post
- **Y** hago escribo el título del post
- **Y** hago click en el cuerpo del post
- **Y** hago click en el botón de más
- **Y** hago click en la opción de HTML
- **Y** lleno los campos requeridos de HTML
- **Y** hago click en publicar post
- **Entonces** verifico que el post creado tenga el contenido HTML

### Descripción
Este escenario sirve para validar si es permitido crear un post con contenido HTML

---

## Escenario: Intentar a crear un post con contenido Markdown
- **Dado** que hago login en ghost
- **Y** hago click en nuevo post
- **Y** hago click título del post
- **Y** hago escribo el título del post
- **Y** hago click en el cuerpo del post
- **Y** hago click en el botón de más
- **Y** hago click en la opción de Markdown
- **Y** lleno los campos requeridos de Markdown
- **Y** hago click en publicar post
- **Entonces** verifico que el post creado tenga el contenido Markdown

### Descripción
Este escenario sirve para validar si es permitido crear un post con contenido Markdown.

---

## Escenario: Intentar a crear un post con contenido HTML usando el shortcut "/"
- **Dado** que hago login en ghost
- **Y** hago click en nuevo post
- **Y** hago click título del post
- **Y** hago escribo el título del post
- **Y** hago click en el cuerpo del post
- **Y** hago escribo "/"
- **Y** hago click en la opción de HTML
- **Y** lleno los campos requeridos de HTML
- **Y** hago click en publicar post
- **Entonces** verifico que el post creado tenga el contenido HTML.

### Descripción
Este escenario sirve para validar si es permitido crear un post con contenido HTML usando el shortcut "/" el cual es transversal a todas las funcionalidades de post.

