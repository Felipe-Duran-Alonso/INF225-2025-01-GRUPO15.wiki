**Endpoint 1: Vista editar_requerimientos**

* Caso de Prueba 1 - Editar campo objetivo, dejandolo vacío:

 Este test verifica que el sistema permita modificar el campo "Objetivo" de un requerimiento estableciendo su valor como una cadena vacía ("").
Pasos ejecutados:

> 1. Se simula un primer POST para activar la edición del campo "Objetivo"
> 2. Luego, se envía un segundo POST con el nuevo valor del formulario, donde se establece el campo "Objetivo" como vacío.
> 3. Se verifica que el campo "Objetivo" efectivamente haya quedado vacío.

Resultado del test: El test demuestra que el campo "Objetivo" al ser modificado, si puede quedar como una cadena vacía. Esto nos informa a nosotros de un problema, ya que ningún campo de algún requerimiento debería quedar vacío.

* Caso de Prueba 2 - Eliminar un requerimiento existente:

Este test verifica que el sistema permita eliminar correctamente un requerimiento existente.

Pasos ejecutados:
> 1. Se simula un POST indicando la intención de eliminar el requerimiento.
> 2. Se verifica que la respuesta redirige correctamente a la vista de lista de requerimientos (ver_requerimientos).
> 3. Se consulta la base de datos para comprobar que el requerimiento con el ID correspondiente ya no existe.

Resultado del test: El test confirma que el requerimiento fue eliminado exitosamente. La redirección se realizó correctamente y la consulta a la base de datos indica que el requerimiento ya no está presente. Esto valida que el sistema maneja correctamente la eliminación de requerimientos.

![test_modificar_requerimiento_resultadoH3](https://github.com/user-attachments/assets/54ed483e-a96b-4d1a-8ad9-22885edc4a6f)
> _Notar que se introdujo dentro de la carpeta myapp/test/_

**Endpoint 2: IA resumen de texto**

* Caso de prueba 3 - Texto con caracteres especiales:

Este test verifica que la IA para resumir texto procese correctamente entradas que contengan caracteres especiales como acentos, ñ, emojis y símbolos matemáticos.

Pasos ejecutados:
> 1. Se define un texto que contiene distintos caracteres especiales y símbolos.
> 2. Se realiza un POST a la vista correspondiente enviando el texto generado.
> 3. Se comprueba que la respuesta del servidor tenga código de estado 200 (la página se procesa sin errores).
> 4. Se obtiene el resumen generado por la IA desde el contexto de la respuesta.
> 5. Se verifica que el resumen generado sea correcto.

Resultado del test: El test demuestra que al enviar el texto con caracteres especiales, la IA es capaz de procesarlo correctamente.

* Caso de prueba 4 - Texto largo:

Este test verifica el comportamiento de la IA al enviarle un texto largo para que lo resuma.

Pasos ejecutados:
> 1. Se genera un texto extenso (3000 palabras)
> 2. Se realiza un POST a la vista correspondiente enviando el texto generado.
> 3. Se comprueba que la respuesta del servidor tiene código de estado 200, lo cual indica que la página no se cae y responde correctamente.
> 4. Se analiza el contenido de la respuesta para verificar si la IA retornó un mensaje de error (se busca la cadena "ERROR:" en la respuesta).

Resultado del test: El test demuestra que al enviar un texto largo, el sistema no presenta fallos de ejecución (la vista responde con estado 200), pero la IA devuelve un mensaje de error. Esto indica que actualmente el sistema no es capaz de procesar correctamente textos largos para generar un resumen, lo cual representa una limitación funcional que debe ser abordada.

![test_IA_resultadoH3](https://github.com/user-attachments/assets/02e7635c-60a8-4412-a56e-e0f3db4772f1)
> _Notar que se introdujo dentro de la carpeta myapp/test/_

Los comandos para ejecutar los test son: 

->python manage.py test myapp.tests (Ejecuta todos los tests)

->python manage.py test myapp.tests.nombreArchivo (Ejecuta los tests de solo un endpoint, es decir, los dos tests correspondientes a un endpoint)

nombreArchivo es el nombre del archivo .py de los test (test_modificar_requerimiento o test_IA)