A la hora de modificar requerimientos, a partir de los test descubrimos que se podía dejar un campo completamente vacío, lo cual no debería ser posible.
Al editar un requerimiento, el cambio realizado debe hacer efecto en el requerimiento.

Para un texto que se pase, este debe generarse independiente de su formato. Para ello pasaremos un mismo texto en distintos formatos y deben ser resumidos de forma exitosa.

Para un texto que cumpla con la justa cantidad de tokens debe poder ser resumido.
<table>
  <thead>
    <tr>
      <th>Endpoint</th>
      <th>Número caso de prueba</th>
      <th>Input</th>
      <th>Salida esperada</th>
      <th>Contexto de ejecución</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="2">Vista editar requerimientos</td>
      <td>1</td>
      <td>Seleccionar un requerimiento y modificar el campo "Objetivo" dejándolo vacío</td>
      <td>El sistema debería bloquear el guardado y mostrar un mensaje de error, por ejemplo "No puede quedar el campo vacío"</td>
      <td>Vista de edición de requerimiento, validando que el campo "Objetivo" no pueda ser vacío</td>
    </tr>
    <tr>
      <td>2</td>
      <td>Seleccionar un requerimiento existente y hacer click en el boton de eliminar</td>
      <td>El requerimiento debe ser eliminado satisfactoriamente de la base de datos y no debe estar presente en la lista de requerimientos</td>
      <td>En la página de "Modificar requerimientos" se presenta una lista con requerimientos creados previamente. El usuario hace click en el botón de eliminar asociado. Esta acción debería activar la lógica correspondiente en el backend para eliminar el requerimiento seleccionado de la base de datos y actualizar la interfaz para reflejar el cambio.</td>
    </tr>
    <tr>
      <td rowspan="2">Endpoint 2</td>
      <td>3</td>
      <td>Seleccionar otro requerimiento y cambiar el campo "Objetivo"</td>
      <td>El sistema debería guardar los cambios correctamente</td>
      <td>Vista de edición de requerimiento, validando que el campo "Objetivo" pueda modificarse correctamente</td>
    </tr>
    <tr>
      <td>4</td>
      <td>Otro input aquí</td>
      <td>Otra salida esperada</td>
      <td>Otro contexto de ejecución aquí</td>
    </tr>
  </tbody>
</table>