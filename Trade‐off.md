A raíz de los concern identificados anteriormente, logramos identificar los trade-off asociados. En otras palabras, las degradaciones de un atributo a raíz del mejoramiento de una parte del sistema.

###  Concern: **Reducción del tiempo de generación de los contenidos**

####  Trade-offs identificados:

- **Rendimiento (Performance) vs. Modificabilidad**  
  Incorporar paralelización, scraping optimizado y uso avanzado de hardware (como GPU) aumenta la complejidad del sistema, dificultando su mantenimiento y evolución futura.

- **Rendimiento (Performance) vs. Fiabilidad**  
  Procesos altamente paralelos o veloces pueden comprometer la calidad del contenido (errores en resúmenes, pérdida de datos, etc.).

- **Rendimiento (Performance) vs. Seguridad**  
  Scraping masivo y rápido sin suficiente sanitización o control puede generar vulnerabilidades o provocar bloqueos por parte de sitios externos.

###  Concern: **Acceso a información confiable generada a partir del sistema (Resúmenes y boletines)**

####  Trade-offs identificados:

- **Fiabilidad vs. Disponibilidad** *(disponibilidad está en el top 10 como atributo de calidad)*  
  Requiere una validación previa que retrasa la publicación, afectando el acceso inmediato al contenido.

- **Fiabilidad vs. Rendimiento (Performance)**  
  Agregar revisiones humanas y lógica de control incrementa la latencia del sistema, especialmente en escenarios con mucho contenido.

- **Fiabilidad vs. Deployabilidad**  
  La necesidad de versionado y control de marcas para gestionar el estado de los contenidos introduce complejidad en los ciclos de despliegue y pruebas.

- **Fiabilidad vs. Modificabilidad**  
  Las reglas de revisión y validación, si están fuertemente acopladas, pueden dificultar futuras modificaciones del sistema.

###  Concern: **Facilitar el acceso y la gestión de contenidos (Boletines)**

####  Trade-offs identificados:

- **Usabilidad vs. Modificabilidad**  
  Interfaces simples pueden ser difíciles de extender o mantener si están diseñadas de forma rígida o con poca modularidad.

- **Usabilidad vs. Seguridad**  
  Interfaces muy accesibles, sin suficiente control de acceso o autenticación, pueden abrir puertas a fallos de seguridad o fuga de datos.

- **Usabilidad vs. Deployabilidad**  
  Una experiencia de usuario personalizada o compleja puede dificultar la automatización de pruebas, aumentar los errores en despliegues y alargar el ciclo de desarrollo.

- **Usabilidad vs. Interoperabilidad**  
  Interfaces pensadas solo para humanos pueden dificultar la integración con otros sistemas si no se usan estándares o formatos compatibles.
