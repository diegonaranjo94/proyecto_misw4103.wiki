| Funcionalidades |
|-----------------|
|                 |
| Editar Post     |
|                 |
|                 |
|                 |

---

## Escenario: Editar una publicación existente solo con el título cambiado
### Funcionalidad: Editar Post
- **Dado** que ingreso a Ghost
- **Y** hay una publicación existente que está publicada
- **Cuando** navego a la página de edición de la publicación
- **Y** actualizo el título a un valor generado automáticamente (`$name1`)
- **Y** hago clic en el botón de actualización
- **Entonces** debería ver un mensaje de confirmación
- **Y** el título de la publicación debería ser el valor generado automáticamente (`$$name1`)

### Descripción
Este escenario prueba la capacidad de editar una publicación existente en Ghost cambiando solo el título. Verifica que el título actualizado, generado automáticamente, se refleje en la publicación después de la edición.

---

## Escenario: Editar una publicación con solo el contenido cambiado
### Funcionalidad: Editar Post
- **Dado** que ingreso a Ghost
- **Y** hay una publicación existente que está publicada
- **Cuando** navego a la página de edición de la publicación
- **Y** actualizo el contenido a un valor generado automáticamente (`$name2`)
- **Y** hago clic en el botón de actualización
- **Entonces** debería ver un mensaje de confirmación
- **Y** el contenido de la publicación debería ser el valor generado automáticamente (`$$name2`)

### Descripción
Este escenario verifica la funcionalidad de editar una publicación cambiando solo el contenido. Asegura que el contenido actualizado, generado automáticamente, se guarde y muestre correctamente.

---

## Escenario: Editar una publicación con título y contenido cambiados
### Funcionalidad: Editar Post
- **Dado** que ingreso a Ghost
- **Y** hay una publicación existente que está publicada
- **Cuando** navego a la página de edición de la publicación
- **Y** actualizo el título a un valor generado automáticamente (`$name3`)
- **Y** actualizo el contenido a un valor generado automáticamente (`$name4`)
- **Y** hago clic en el botón de actualización
- **Entonces** debería ver un mensaje de confirmación
- **Y** el título de la publicación debería ser el valor generado automáticamente (`$$name3`)
- **Y** el contenido de la publicación debería ser el valor generado automáticamente (`$$name4`)

### Descripción
Este escenario prueba la capacidad de editar simultáneamente el título y el contenido de una publicación. Asegura que tanto el título como el contenido actualizados, generados automáticamente, se reflejen según lo esperado.

---

## Escenario: Editar una publicación manteniendo el título y el contenido originales sin cambios
### Funcionalidad: Editar Post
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
### Funcionalidad: Editar Post
- **Dado** que ingreso a Ghost
- **Y** hay una publicación existente que está publicada
- **Cuando** navego a la página de edición de la publicación
- **Y** actualizo el título a un valor generado automáticamente (`$name5`)
- **Y** actualizo el contenido a un valor generado automáticamente (`$name6`)
- **Y** hago clic en el botón de abandonar
- **Entonces** el título de la publicación debería permanecer igual al valor original
- **Y** el contenido de la publicación debería permanecer igual al valor original

### Descripción
Este escenario prueba la capacidad de revertir los cambios realizados durante el proceso de edición. Asegura que si el usuario decide abandonar sin guardar, se conserven tanto el título como el contenido originales.
