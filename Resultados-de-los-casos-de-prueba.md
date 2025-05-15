**Endpoint 1: Vista editar_requerimientos**

* Caso de Prueba 1 - Editar campo objetivo, dejandolo vacío:

 Este test verifica que el sistema permita modificar el campo "Objetivo" de un requerimiento estableciendo su valor como una cadena vacía ("").
Pasos ejecutados:
> 1. Se simula un primer POST para activar la edición del campo "Objetivo"
> 2. Luego, se envía un segundo POST con el nuevo valor del formulario, donde se establece el campo "Objetivo" como vacío.
> 3. Se verifica que el campo "Objetivo" efectivamente haya quedado vacío.

Resultado del test: El test demuestra que el campo "Objetivo" al ser modificado, si puede quedar como una cadena vacía. Esto nos informa a nosotros de un problema, ya que ningún campo de algún requerimiento debería quedar vacío.

* Caso de Prueba 2 - Eliminar un requerimiento existente:

Este testo verifica que el sistema permita eliminar correctamente un requerimiento existente.

Pasos ejecutados:
> 1. Se simula un POST indicando la intención de eliminar el requerimiento.
> 2. Se verifica que la respuesta redirige correctamente a la vista de lista de requerimientos (ver_requerimientos).
> 3. Se consulta la base de datos para comprobar que el requerimiento con el ID correspondiente ya no existe.

Resultado del test: El test confirma que el requerimiento fue eliminado exitosamente. La redirección se realizó correctamente y la consulta a la base de datos indica que el requerimiento ya no está presente. Esto valida que el sistema maneja correctamente la eliminación de requerimientos.

**Endpoint 2: IA resumen de texto**

* Caso de prueba 3 - Texto con caracteres especiales:

* Caso de prueba 4 - Texto largo:
