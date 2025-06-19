Los puntajes siguieron la siguiente escala (distribuidos de forma creciente): 

`xxs, xs, s, m, l, xl, xxl`

> _Usando la herramienta de [planning poker](https://www.planningpoker.com/)._

|    Historia de usuario   |    Puntaje     |
| ------------- | ------------- |
| [Integrar nuevas fuentes confiables.](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/issues/1) |  _xl_ |
| [Notificaciones de nueva información.](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/issues/2) |  _m_  |
| [Análisis de datos.](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/issues/3) |  _m_  |
| [Modificar boletín con WYSIWYG.](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/issues/5) |  _l_  |
| [Exportar boletines en diferentes formatos de archivos.](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/issues/4) |  _xxl_  |

Se puede ver debido a los puntajes obtenidos que la HU mas prioritaria es _'Exportar boletines en diferentes formatos de archivos'_, por lo mismo se estableció el plan de acción:
1. Seleccionar librería para realizar cambios en el tipo de archivo.
2. Implementar funciones en el backend necesarias para hacer la transformación. 
3. Generar las vistas a nivel de código, así como también el frontend. 
4. Implementar los formularios necesarios para garantizar el correcto curso de la información. 
5. Revisar que sigan funcionando correctamente las opciones de descarga y visualización web implementadas hasta la fecha. 


>_Se ve plasmado en  los [comentarios](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/issues/4#issuecomment-2826088695) pertenecientes a la misma historia de usuario_

 Nos decantamos como grupo en esta HU, para dar por finalizado el desarrollo de las funcionalidades básicas del modelo de datos del sistema (Considerando ingreso y acceso a la data). De esta forma en el consenso al que llegamos se planifico de forma tal que una vez terminado esto se comenzara a desarrollar las funcionalidades de valor para el sistema (implicadas ya en la confección del boletín).<br>
La posibilidad de exportar los boletines en distintos formatos (PDF, Word, HTML) permite adaptarse a las necesidades de distintos públicos objetivo, facilitando su acceso, distribución y reutilización en diversos contextos profesionales. Esta funcionalidad aporta un valor inmediato y tangible, mejorando la experiencia del usuario y ampliando el impacto del boletín.

## Re-estimación de historias de usuario

Se siguió la misma escala mencionada en la estimación realizada anteriormente. En base a esto, se llego a los siguientes puntajes:

|    Historia de usuario   |    Puntaje     |
| ------------- | ------------- |
| [Integrar nuevas fuentes confiables.](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/issues/1) |  _xxl_ |
| [Notificaciones de nueva información.](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/issues/2) |  _m_  |
| [Análisis de datos.](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/issues/3) |  _s_  |
| [Modificar boletín con WYSIWYG.](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/issues/5) |  _xl_  |
| [Exportar boletines en diferentes formatos de archivos.](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/issues/4) |  _xs_  |

En cuanto a la escala, se pudieron ver cambios drásticos respecto a lo estimado inicialmente. Esto se debe principalmente a la subestimación de ciertas funciones y sobre estimación de otras. Específicamente esto se refleja en el caso de Integrar nuevas fuentes y exportar boletines respectivamente.

En el caso de la primera, esta esta relacionada directamente con el principal requisito funcional del sistema, el cual seria la generación de boletines y resúmenes de fuentes a partir de modelos de IA. En cuanto a su implementación, esto se dejo muy encaminado para lo que pasaría a ser una implementación final, faltando únicamente el desarrollo de un algoritmo de iteración sobre los resúmenes para generar el resumen. Se paso esto a la principal prioridad ya que al terminarse esto el proyecto llegaría a un estado de avance considerable funcionalmente hablando. 

En cambio, exportar en diferentes formatos es una funcionalidad que ya se encuentra en un nivel de avance prácticamente pleno. Creemos que este requisito se sobre estimo, ya que no va relacionado directamente con el core de las funcionalidades requeridas por el cliente. En este caso se puede ver que pasa mas a un segundo plano respecto a la HU mencionado anteriormente, especialmente en el nivel actual de desarrollo, puesto que el manejo de distintos formatos ya se encuentra en un nivel funcionalmente aceptable. 

En cuanto a las otras historias de usuario, detectadas en los requerimientos del sistema, se puede ver que de forma general se mantuvo el orden de prioridad a excepción de la implementación de análisis de datos. En cuanto a este requerimiento creemos que pasa a un tercer plano comparado con los requerimientos de notificaciones y modificación de boletines, puesto que estos últimos generan mayor satisfacción a la hora de presentar el proyecto al cliente. Se suma a esto que análisis de datos fue mencionado mas bien como una implementación extra sobre el programa, lo cual nos hizo replantear si realmente ataca al core del sistema. Esto nos permitió estimar por sobre los requisitos funcionales en comparación a los extra funcionales. 