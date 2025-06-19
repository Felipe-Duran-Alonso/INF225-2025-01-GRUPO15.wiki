## Pruebas diseñadas

Las 3 pruebas diseñadas fueron: 

Descarga de PDF(Boletín): Esta prueba simula la acción de múltiples usuarios descargando un boletín en formato PDF desde la plataforma. La finalidad es verificar si el sistema puede soportar solicitudes masivas de descarga sin degradar su tiempo de respuestas ni generar errores en el servidor.

* Cantidad de usuarios concurrentes: 90

* Duración de la prueba: 30 segundos

* Endpoint probado: /descargar_pdf/ asociada a view ver_boletines

* Criterio esperado: Tiempo de respuesta promedio por solicitud inferior o igual a 1 segundo.

Ingreso de requerimientos: Esta prueba simula a múltiples usuarios creando nuevos requerimientos al mismo tiempo. Un requerimiento consta de tres campos: objetivo, región y descripción. El propósito de esta prueba es validar la capacidad del sistema de manejar inserciones concurrentes a la base de datos sin provocar bloqueos o retrasos considerables.

* Cantidad de usuarios concurrentes: 90

* Duración de la prueba: 30 segundos

* Endpoint probado: /requerimiento/ asociada a view requerimientos

* Criterio esperado: Tiempo de respuesta promedio por solicitud inferior a 0.5 segundos.

Generación de Resumen con IA: Esta prueba está orientada a evaluar el rendimiento del endpoint que permite resumir un texto utilizando un modelo de IA local. Debido a la naturaleza intensiva de esta operación (procesamiento de texto y uso de modelo IA), la cantidad de usuarios concurrentes definida es menor para evitar una sobrecarga que inutilice el servidor.

* Cantidad de usuarios concurrentes: 15

* Duración de la prueba: 5 segundos

* Endpoint probado: /resumir_texto1/ asociado a view resumir_texto1

* Criterio esperado: Debido a que la generación de resúmenes implica el uso de un modelo de inteligencia artificial ejecutado localmente —y considerando que el equipo de prueba presenta limitaciones de CPU— se espera que cada solicitud pueda demorar hasta 1 minuto por respuesta individual sin ser considerada como fallo.
No se espera que este endpoint responda en tiempos similares a operaciones de base de datos o descarga de archivos, ya que la complejidad computacional es mayor. El criterio aceptable considera este tiempo elevado como normal bajo estas condiciones técnicas.

## Ejecución de prueba

La prueba elegida para testear fue la descarga de PDF, ya que representa una funcionalidad central de la página web, con alta probabilidad de uso concurrente por parte de los usuarios. Además, este endpoint permitió evaluar de manera directa la capacidad del servidor para manejar múltiples solicitudes simultáneas sin la complejidad adicional de procesos intensivos como la generación de resúmenes con IA, cuyo funcionamiento, en nuestro caso, también depende de la CPU del usuario.

A continuación, se presenta el gráfico de tiempo de respuesta correspondiente a la prueba de rendimiento realizada, junto con el informe de resumen. 

En esta prueba se simularon 90 usuarios concurrentes durante un periodo de 30 segundos.

![Gráfico de response time](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/blob/master/loadtests/Response%20Time%20Graph.png?raw=true)

![Summary report](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/blob/master/loadtests/Summary%20report.png?raw=true)

### Resultados

El gráfico de tiempo de respuesta obtenido muestra una variabilidad significativa. Los tiempos oscilaron entre un mínimo de 8 ms y un máximo de 12472 ms, con un promedio de 3858 ms (3.835 segundos). Este valor supera el criterio esperado de 1 segundo definido previamente.

Algunos factores encontrados que afectan esta falta de rendimiento son:
* Uso de SQLite como motor de base de datos: Al realizar la prueba de carga, se observó que las operaciones de escritura sobre la base de datos, específicamente la instrucción que incrementa el contador de vistas de cada boletín PDF (boletin.descargas += 1 y boletin.save()), generaron un impacto significativo en los tiempos de respuesta. El tiempo promedio de respuesta se mantuvo en torno a los 3.672 ms con estas líneas activas. Sin embargo, al eliminar dichas operaciones con el fin de comprobar su impacto en el rendimiento, se notó una reducción en los tiempos de respuesta, demostrando que el acceso concurrente a la base de datos es un factor crítico que degrada el rendimiento general del sistema. Esto se debe a las limitaciones inherentes de SQLite, que, al ser un motor de base de datos ligero, impone bloqueos a nivel de archivo para gestionar la concurrencia, generando cuellos de botella incluso en operaciones aparentemente simples. Si bien también se produjeron errores "database is locked", estos reflejan la misma problemática de fondo: SQLite no está diseñado para escenarios de alta concurrencia en escritura.

* Uso del servidor de desarrollo Django: Durante las pruebas se utilizó el servidor de desarrollo (manage.py runserver), el cual no está optimizado para manejar múltiples peticiones concurrentes, ya que funciona de manera mono hilo por defecto. Esto limita la capacidad del sistema para procesar múltiples solicitudes simultáneamente, afectando negativamente los tiempos de respuesta en escenarios de carga elevada. 

* Ausencia de optimización en las consultas a la base de datos: Las operaciones de obtención y actualización de datos no han sido optimizadas ni analizadas en términos de índices, cachés o uso de consultas atómicas. Esto puede contribuir a un aumento en el tiempo de ejecución de las operaciones de base de datos bajo alta concurrencia.




