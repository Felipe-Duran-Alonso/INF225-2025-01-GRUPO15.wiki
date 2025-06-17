## Detección de issues afectadas
Al momento de ejecutar la revisión de código se evidenciaron las buenas practicas empleadas a lo largo del desarrollo del proyecto, principalmente ya que los principales errores capturados fueron los siguientes.

![image](https://github.com/user-attachments/assets/5a58be6a-eb59-4afd-ad0e-4d294d48fcac)
![image](https://github.com/user-attachments/assets/5c40fc3f-ffc0-4be0-ad57-392006dabafb)
![image](https://github.com/user-attachments/assets/9604d652-3b9b-4079-adff-0cab44d76921)

En todos esos casos se ve que fueron problemas de formato o malas practicas sintácticas. Por lo mismo decidimos dedicar el trabajo a código que pueda generar problemas reales en el funcionamiento del código. 

**Baja modificabilidad:** _([WHERE](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/blob/f0548665a931fe3b06e6268ba20896e9d1008498/inspections/HardcodeoNombres_Donde.png), [WHY](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/blob/f0548665a931fe3b06e6268ba20896e9d1008498/inspections/HardcodeoNombres_Porque.png))_
<br>En la primera captura se puede evidenciar que ese template en particular fue escrito "a mano", para que lo renderice la vista, en tres ocasiones. Lo mencionado es altamente ineficiente ya que hace tediosa la manipulación de nombres de archivos, haciendo que tenga un grado de modificabilidad bajo, considerando que todos los render de vistas se realizaron de la misma forma. 
<br>Por lo mismo se optara por una solución generalizada que permita la variación futura de los nombres de una forma sencilla, ya que hasta el momento de realizar la prueba se volvía una tarea tediosa y poco segura, puesto que era altamente probable quedar con modificaciones pendientes.

**Manejo de excepciones omitida:** _([WHERE](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/blob/f0548665a931fe3b06e6268ba20896e9d1008498/inspections/ExcepcionIA_Donde.png), [WHY](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/blob/f0548665a931fe3b06e6268ba20896e9d1008498/inspections/ExcepcionIA_Porque.png))_
<br>Este punto estaba manejado de forma funcional, pero sumamente ineficiente. Al continuarse de forma infinita hasta que se obtenga una respuesta por parte de la IA, lo hacia peligroso desde el punto de vista de consumo de componentes del equipo ya que fácilmente se podría acaparar con los recursos de forma indeterminada. El no manejar dichos errores evita la posibilidad de solución de los mismos, lo cual es complejo desde el punto de vista de escalabilidad ya que se podría estar dependiendo de la "suerte" para recibir o no respuesta. 

## Solución de recomendaciones 

**Baja modificabilidad:** 
<br>Para solventar esta carencia se opto por generar un [nuevo archivo](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/blob/1d2035c2ec16793e2421e6321ab6fe8ec4ec7dac/djangoproject/myapp/templates_names.py), el cual contenga todos los nombres de los archivos, almacenándolos como constante. De esta forma se puede importar dicha "lista" de nombres en cada archivo que se requiera usar algún template. Esto hace que a futuro sea mucho mas fácil la modificabilidad de los archivos, propagando dicho cambios en cascada. Siguiendo en la misma linea, con el fin de optimizar el orden se separaron los templates por temáticas en distintos directorios, siendo estos concatenados con los templates según corresponda. Ambas inclusiones se complementaron para lograr un acceso intuitivo a las pantallas, así como también se favorece la escalabilidad del proyecto.

> _Se pueden ver las modificaciones al detalle en los commit "[corrección nombres](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/commit/8abbd52b6bab882224b48a2e8637cd9284d764a9)" y "[corrección nombres 2](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/commit/ca8e1fbeaacab6329b23123a82529bce198281b9)"_


**Manejo de excepciones omitida:** 

> _Se pueden ver las modificaciones al detalle en el commit "[Manejo de excepción IA](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/commit/48b88e2701bc0cab1afe2ec36c4d53847be6dcaf)"_


**Resultados** 
<br>En lo que respecta al resultado de dichas modificaciones, se filtro mediante fecha para revisar así únicamente el código de los commit mencionado (quality issues), evidenciándose en la [captura correspondiente](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/blob/22dab23c84ed366f7a273f7ba970111b3af5c641/inspections/Re-inspeccion.png). 
En dicha inspección se pudo ver que las modificaciones empleadas fueron bastante asertivas (funcionalmente hablando), puesto que se vieron únicamente errores relacionados a la semántica. 

Los primeros dos haciendo referencia a que se deberían importar únicamente las constantes a usar en el archivo ".py" asociado _([WHERE](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/blob/22dab23c84ed366f7a273f7ba970111b3af5c641/inspections/Re-inspeccionImport_Donde.png), [WHY](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/blob/22dab23c84ed366f7a273f7ba970111b3af5c641/inspections/Re-inspeccionImport_Porque.png))_, decidimos no implementar dicha sugerencia principalmente para que no sea tediosa la inclusión de los archivos ".html" a cada una de componentes, siguiendo así una lógica de llegar y usar. Desde el punto de vista del uso de las constantes definidas, se tenderán a usar todas las generadas, por lo que sirve incluir todos los valores.

El segundo tipo de recomendación encontrada en la inspección fue la de comentarios dentro del código ([WHERE](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/blob/22dab23c84ed366f7a273f7ba970111b3af5c641/inspections/Re-inspeccionComentario_Donde.png), [WHY](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/blob/22dab23c84ed366f7a273f7ba970111b3af5c641/inspections/Re-inspeccionComentario_Porque.png)). Dicha recomendación fue desechada ya que esas llamadas a funciones (en este caso solo "print"), se han utilizado a lo largo de la implementación para ir debuggeando la implementación de la IA. Por esto mismo optamos por dejarlos, porque al estar posicionados en posiciones clave, facilitaran el posterior trackeo de errores. 