## Detección de issues afectadas
Al momento de ejecutar la revisión de código se evidenciaron las buenas practicas empleadas a lo largo del desarrollo del proyecto, principalmente ya que los principales errores capturados fueron los siguientes.

![image](https://github.com/user-attachments/assets/5a58be6a-eb59-4afd-ad0e-4d294d48fcac)
![image](https://github.com/user-attachments/assets/5c40fc3f-ffc0-4be0-ad57-392006dabafb)
![image](https://github.com/user-attachments/assets/9604d652-3b9b-4079-adff-0cab44d76921)

En todos esos casos se ve que fueron problemas de formato o malas practicas sintácticas. Por lo mismo decidimos dedicar el trabajo a código que pueda generar problemas reales en el funcionamiento del código. 

**Baja modificabilidad:** _([WHERE](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/blob/f0548665a931fe3b06e6268ba20896e9d1008498/inspections/HardcodeoNombres_Donde.png), [WHY](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/blob/f0548665a931fe3b06e6268ba20896e9d1008498/inspections/HardcodeoNombres_Porque.png))_

En la primera captura se puede evidenciar que ese template en particular fue escrito "a mano", para que lo renderice la vista, en tres ocasiones. Lo mencionado es altamente ineficiente ya que hace tediosa la manipulación de nombres de archivos, haciendo que tenga un grado de modificabilidad bajo, considerando que todos los render de vistas se realizaron de la misma forma. 

Por lo mismo se optara por una solución generalizada que permita la variación futura de los nombres de una forma sencilla, ya que hasta el momento de realizar la prueba se volvía una tarea tediosa y poco segura, puesto que era altamente probable quedar con modificaciones pendientes.

**Manejo de excepciones omitida:** _([WHERE](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/blob/f0548665a931fe3b06e6268ba20896e9d1008498/inspections/ExcepcionIA_Donde.png), [WHY](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/blob/f0548665a931fe3b06e6268ba20896e9d1008498/inspections/ExcepcionIA_Porque.png))_

Este punto estaba manejado de forma funcional, pero sumamente ineficiente. Al continuarse de forma infinita hasta que se obtenga una respuesta por parte de la IA, lo hacia peligroso desde el punto de vista de consumo de componentes del equipo ya que fácilmente se podría acaparar con los recursos de forma indeterminada. El no manejar dichos errores evita la posibilidad de solución de los mismos, lo cual es complejo desde el punto de vista de escalabilidad ya que se podría estar dependiendo de la "suerte" para recibir o no respuesta. 

## Solución de recomendaciones 

**Baja modificabilidad:** _([Correccion](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/blob/48b88e2701bc0cab1afe2ec36c4d53847be6dcaf/djangoproject/myapp/templates_names.py))_


> _Se pueden ver las modificaciones al detalle en los commit "[corrección nombres](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/commit/8abbd52b6bab882224b48a2e8637cd9284d764a9)" y "[corrección nombres 2](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/commit/ca8e1fbeaacab6329b23123a82529bce198281b9)"_

**Manejo de excepciones omitida:** _([Correccion](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/blob/48b88e2701bc0cab1afe2ec36c4d53847be6dcaf/djangoproject/myapp/IA_utils.py))_

> _Se pueden ver las modificaciones al detalle en el commit "[Manejo de excepción IA](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/commit/48b88e2701bc0cab1afe2ec36c4d53847be6dcaf)"_