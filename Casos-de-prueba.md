A la hora de modificar requerimientos, a partir de los test descubrimos que se podía dejar un campo completamente vacío, lo cual no debería ser posible.
Al editar un requerimiento, el cambio realizado debe hacer efecto en el requerimiento.

Para un texto que se pase, este debe generarse independiente de su formato. Para ello pasaremos un mismo texto en distintos formatos y deben ser resumidos de forma exitosa.

Antes de continuar, es necesario aclarar que para los test que realizamos, definimos como endpoints las vistas internas de django (vistas hechas en el archivo view.py) que contienen solicitudes HTTP (GET O POST) al no poseer una API como tal. Las respuestas entregadas no lo hacen en formato JSON como lo haría una API típica, sino que devuelven una página HTML renderizada con render() o realizan redirecciones con redirect(), con esta característica podemos continuar con el testeo y planificar los casos de prueba.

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
      <td rowspan="2">Vista editar_requerimientos</td>
      <td>1</td>
      <td>Seleccionar un requerimiento y modificar el campo "Objetivo" dejándolo vacío</td>
      <td>El sistema debería bloquear el guardado y mostrar un mensaje de error, por ejemplo "No puede quedar el campo vacío"</td>
      <td>En la interfaz de modificar requerimientos, el usuario selecciona un requerimiento existente, modifica el campo "Objetivo" dejandolo vacío e intenta guardar los cambios.</td>
    </tr>
    <tr>
      <td>2</td>
      <td>Seleccionar un requerimiento existente y hacer click en el boton de eliminar</td>
      <td>El requerimiento debe ser eliminado satisfactoriamente de la base de datos y no debe estar presente en la lista de requerimientos</td>
      <td>En la página de "Modificar requerimientos, se muestra una lista de requerimientos existentes. El usuario hace click en el botón de eliminar asociado al requerimiento.</td>
    </tr>
    <tr>
      <td rowspan="2">IA de resúmen de texto</td>
      <td>3</td>
      <td>Pasar un texto que contenga diferentes carácteres especiales (por ejemplo, ñ, acentos, emojis, formulas matemáticas) para que la IA lo resuma</td>
      <td>El texto resumido correctamente y de manera coherente sin importar los caracteres especiales presentes</td>
      <td>En la interfaz web de "Resumir" el usuario procede a introducir contenido de texto que contiene una mezcla de caracteres especiales como acentos, emojis, etc.</td>
    </tr>
    <tr>
      <td>4</td>
      <td>Pasar un texto largo (aproximadamente mayor a 1500 palabras) para que la IA lo resuma</td>
      <td>Un resúmen correcto y coherente sobre el texto enviado</td>
      <td>En la interfaz web de "Resumir" el usuario procede a introducir contenido de texto largo (aprox. mayor o igual a 1500 palabras).</td>
    </tr>
  </tbody>
</table>
