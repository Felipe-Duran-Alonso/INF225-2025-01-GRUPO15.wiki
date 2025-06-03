A raíz de los consern identificados anteriormente, logramos identificar los trade-off asociados. En otras palabras, las degradaciones de un atributo a raíz del mejoramiento de una parte del sistema.

A raíz de los *concerns* identificados anteriormente, fue posible determinar los **trade-offs arquitectónicos** asociados. Es decir, los compromisos que se generan al mejorar ciertos aspectos del sistema a costa de degradar otros atributos de calidad.

---
###  Concern: **Reducción del tiempo de generación de los contenidos**

####  Trade-offs identificados:

###  Concern: **Acceso a información confiable generada a partir del sistema (Resúmenes y boletines)**

####  Trade-offs identificados:

- **Fiabilidad vs. Disponibilidad**  
  La necesidad de validación humana introduce una espera antes de que la información esté disponible, lo cual puede afectar la inmediatez del acceso a los contenidos.

- **Fiabilidad vs. Rendimiento**  
  Añadir flujos de revisión y control puede ralentizar el ciclo de procesamiento general del sistema (más pasos, más lógica de control), lo que incrementa la latencia del sistema en escenarios de alta carga.

- **Fiabilidad vs. Escalabilidad**  
  El control humano no escala bien: a mayor cantidad de resúmenes generados, mayor carga sobre los validadores humanos. Esto puede requerir automatización parcial o cambios en la estrategia.

- **Fiabilidad vs. Usabilidad**  
  La intervención humana agrega pasos al flujo de trabajo. Si la interfaz no está bien diseñada, puede volverse engorrosa para el usuario encargado de revisar y decidir.

- **Fiabilidad vs. Modificabilidad**  
  Introducir lógicas de validación, marcas de estado y roles de revisión implica nuevas reglas de negocio que aumentan la complejidad del sistema. Esto puede dificultar futuras modificaciones o cambios en la lógica de publicación.

- **Fiabilidad vs. Deployabilidad**  
  Cambios frecuentes en la lógica de control (por ejemplo, nuevas reglas de validación) pueden requerir ajustes frecuentes en despliegues, pruebas o configuraciones, haciendo más lenta la entrega continua.

###  Concern: **Facilitar el acceso y la gestión de contenidos (Boletines)**

####  Trade-offs identificados:

- ** Usabilidad vs. Modificabilidad**  
  Interfaces simples tienden a ocultar lógicas internas complejas, lo que puede dificultar el mantenimiento o la extensión del sistema. Además, si se diseñan de forma muy rígida, se limita la posibilidad de reutilización o adaptación futura.

- ** Usabilidad vs. Seguridad**  
  Al facilitar el acceso y reducir la complejidad de la interfaz, también se podría exponer el sistema a nuevos vectores de ataque. Si los mecanismos de autenticación y control de acceso no están bien implementados, aumenta el riesgo de exposición de información sensible.

- ** Usabilidad vs. Rendimiento (Performance)**  
  La simplificación para el usuario puede trasladar carga al backend, por ejemplo, en filtrado automático o personalización de contenidos, lo cual podría introducir latencia o aumentar el consumo de recursos en el servidor.

- ** Usabilidad vs. Interoperabilidad**  
  Interfaces pensadas solo para usuarios finales podrían entrar en conflicto con requerimientos de integración con otros sistemas. Esto se da, por ejemplo, si se opta por formatos simplificados que no cumplen con estándares de interoperabilidad.

- ** Usabilidad vs. Deployabilidad**  
  Cuanto más personalizada o compleja sea la interfaz en términos de experiencia de usuario, más difícil puede ser automatizar pruebas, mantener consistencia entre entornos y reducir el tiempo de despliegue.
