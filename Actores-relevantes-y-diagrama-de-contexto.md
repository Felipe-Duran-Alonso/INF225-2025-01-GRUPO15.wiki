> En cuanto a esta sección, si bien el cliente menciono la posibilidad de ampliar el universo de fuentes, no se ve afectado de forma directa ya que trabajamos fuentes como un grupo, el cual podría manejar distintos sub conjuntos de forma interna. En lo que respecta al impacto que generara esto a nivel de desarrollo creemos que será nulo, debido a que de momento no se han empezado a manejar las fuentes, ni tampoco los scrapeos. Debido a la importancia de este punto en el desarrollo del proyecto, será fundamental a lo largo del proceso de implementación. En cuanto a los roles dentro de la pagina, tampoco influyen dentro del diagrama, debido a que FIA sigue la misma lógica que el banco de fuentes (agrupación).
En conclusión, consideramos que la lógica del proyecto es la misma, solo que se incorporado tipos de actores o fuentes. Sin embargo, esto no influye en la lógica general, ya que los agrupamos todos en una entidad.
 

### **Los actores principales del entorno:**
1. FIA: interacción por parte de un usuario de la FIA, requiriere la creación de un boletín en particular.
2. Banco de fuentes: Almacena todas las fuentes de interés a las cuales se puede consultar información.
3. Usuario externo: Usuario que podría ser externo a la FIA, puede ver todos los boletines aprobados previamente.

### **Gráficamente las relaciones quedarían de la forma:**

![diagrama de contexto](https://github.com/user-attachments/assets/5eaa2d32-c569-4b37-ba47-41935afd3160)

El sistema incorporaría una IA de selección de fuentes la cual recibe todas las fuentes y filtra según los requerimientos dados. Selecciona cierta cantidad de fuentes que posteriormente se agregaran al boletín. También una IA para la generación del archivo la que recibe las fuentes seleccionadas por la otra IA y los requerimientos del usuario. A partir de esto genera el boletín según el formato estándar. 


