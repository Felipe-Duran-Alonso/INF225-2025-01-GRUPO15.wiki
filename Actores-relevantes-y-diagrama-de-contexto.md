
### **Los actores principales del entorno:**
1. FIA: interacción por parte de un usuario de la FIA, requiriere la creación de un boletín en particular.
2. Banco de fuentes: Almacena todas las fuentes de interés a las cuales se puede consultar información.
3. Usuario externo: Usuario que podría ser externo a la FIA, puede ver todos los boletines aprobados previamente.

### **Gráficamente las relaciones quedarían de la forma:**

![diagrama de contexto](https://github.com/user-attachments/assets/5eaa2d32-c569-4b37-ba47-41935afd3160)

El sistema incorporaría una IA de selección de fuentes la cual recibe todas las fuentes y filtra según los requerimientos dados. Selecciona cierta cantidad de fuentes que posteriormente se agregaran al boletín. También una IA para la generación del archivo la que recibe las fuentes seleccionadas por la otra IA y los requerimientos del usuario. A partir de esto genera el boletín según el formato estándar. 