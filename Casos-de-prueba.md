A la hora de modificar requerimientos, a partir de los test descubrimos que se podía dejar un campo completamente vacío, lo cual no debería ser posible.
Al editar un requerimiento, el cambio realizado debe hacer efecto en el requerimiento.

| Endpoint | Número caso de prueba |    Input   |    Salida esperada     |       Contexto de ejecución     |      
| ------------- | ------------- | ------------- | ------------- | ------------- |
| Vista editar requerimientos | 1 | Seleccionar un requerimiento y dejar el campo "Objetivo" vacío |  El sistema debería bloquear el guardado y mostrar un mensaje de error, por ejemplo "No puede quedar el campo vacío"  | Vista de edición de requerimiento, validando que el campo "Objetivo" no pueda ser vacío | 
|  |  |  |    |  | 
|  |  |  |    |  | 
|  |  |  |    |  | 



