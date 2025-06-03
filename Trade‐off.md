A raíz de los consern identificados anteriormente, logramos identificar los trade-off asociados. En otras palabras, las degradaciones de un atributo a raíz del mejoramiento de una parte del sistema.

A raíz de los *concerns* identificados anteriormente, fue posible determinar los **trade-offs arquitectónicos** asociados. Es decir, los compromisos que se generan al mejorar ciertos aspectos del sistema a costa de degradar otros atributos de calidad.

---
###  Concern: **Reducción del tiempo de generación de los contenidos**

** Objetivo:** Mejorar la experiencia de usuarios externos simplificando la interfaz de acceso a contenidos como boletines, noticias o artículos.

####  Trade-offs identificados:

###  Concern: **Acceso a información confiable generada a partir del sistema (Resúmenes y boletines)**

** Objetivo:** Mejorar la experiencia de usuarios externos simplificando la interfaz de acceso a contenidos como boletines, noticias o artículos.

####  Trade-offs identificados:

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
