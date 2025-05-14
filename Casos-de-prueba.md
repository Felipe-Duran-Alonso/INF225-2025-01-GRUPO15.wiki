A la hora de modificar requerimientos, a partir de los test descubrimos que se podía dejar un campo completamente vacío, lo cual no debería ser posible.
Al editar un requerimiento, el cambio realizado debe hacer efecto en el requerimiento.

| Endpoint | Número caso de prueba |    Input   |    Salida esperada     |       Contexto de ejecución     |      
| ------------- | ------------- | ------------- | ------------- | ------------- |
| Vista editar requerimientos | 1 | Seleccionar un requerimiento y dejar el campo "Objetivo" vacío |  El sistema debería bloquear el guardado y mostrar un mensaje de error, por ejemplo "No puede quedar el campo vacío"  | Vista de edición de requerimiento, validando que el campo "Objetivo" no pueda ser vacío | 
|  |  |  |    |  | 
|  |  |  |    |  | 
|  |  |  |    |  | 



<table>
  <thead>
    <tr>
      <th>Endpoint</th>
      <th>Número</th>
      <th>Input</th>
      <th>Salida esperada</th>
      <th>Contexto de ejecución</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="2">Endpoint 1</td>
      <td>1</td>
      <td>Seleccionar un requerimiento y dejar el campo "Objetivo" vacío</td>
      <td>El sistema debería bloquear el guardado y mostrar un mensaje de error, por ejemplo "No puede quedar el campo vacío"</td>
      <td>Vista de edición de requerimiento, validando que el campo "Objetivo" no pueda ser vacío</td>
    </tr>
    <tr>
      <td>2</td>
      <td>Otro input aquí</td>
      <td>Otra salida esperada</td>
      <td>Otro contexto de ejecución aquí</td>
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