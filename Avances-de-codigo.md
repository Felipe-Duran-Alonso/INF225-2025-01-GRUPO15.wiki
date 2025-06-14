> Se encuentran separadas según el hito respectivo.

### Segunda entrega:
Se mantuvo toda la lógica de programa que se tenia anteriormente, referenciada en el [GitHub anterior](https://github.com/Blindas31/GRUPO5-2024-PROYINF/wiki/Avances-de-c%C3%B3digo#quinta-entrega), sumando a esto las siguientes consideraciones:

Se trabajo en la [HU de exportación en diferentes tipos de archivo](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/issues/4), quedando parcialmente lista. Para esto se modifico la pantalla de visualización de boletines, agregando a esta la funcionalidad requerida (a posterior se usara la misma lógica desarrollada para enviar el documento por correo), de momento se agrego al PDF los formatos HTML y DOCX, a través de la librería _"fitz"_ y _"pdf2docx"_. 

> _Como ya se menciono, el avance de esta HU ayudara a la implementación de WYSIWYG en el sistema._

Finalmente, mencionar que durante esta entrega no se logro utilizar el control de versiones satisfactoriamente, por lo que para la próxima entrega será algo prioritario. En complemento con el desarrollo del manejo de fuentes.

**De forma general, para su correcta ejecución:**
1. Abrir la terminal en la ubicación del [archivo](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/blob/92b51bcf27638a82d677dc48daf255e55bfe1c51/mainHito2.zip) del proyecto.
2. En caso de usar virtualenv escribir "source venv/Scripts/activate", para MacOS y Linux. "venv\Scripts\activate" para Windows.
3. Escribir "python manage.py runserver" (en caso de que no funcioné escribir "python3 manage.py runserver").
4. En la terminal se indicara la url de la página web normalmente "http://127.0.0.1:8000/".


Para testear las distintas clases de usuarios, se recomienda seguir la siguiente guía:

| Tipo de usuario  | Usuario | Clave | Funciones disponibles |
| ------------- | ------------- |------------- |------------- |
| Súper usuario | FIA | FIA123 | Lo mismo que Staff pero permite cambiar configuraciones  |
| Staff | Test | Prueba123 | Lo mismo que usuario sin permisos más modificación de requerimientos, administración de boletines y subir boletines  |
| Sin permisos | Prueba | Clave123 | Lo mismo que usuario externo más ver y enviar requerimientos |
| Usuario externo  | No califica | No califica | Únicamente ver boletines públicos  |

> _Con el fin de testear las modificaciones en la base de datos se recomienda el uso de "http://127.0.0.1:8000/admin". Posteriormente ingresar las credenciales expuestas de "Súper usuario"._

El motor de bases de datos empleado por ahora es sqlite3, pero a futuro se desea migrar a postgresql. A su vez, para mejorar las dependencias se espera usar un contenedor durante las próximas entregas. Debido a lo mencionado, las versiones son (Se probo en 2 ambientes de desarrollo distintos):
1. Python 3.12.5 y 3.10.12
2. Django 5.1.2 y 4.1.1

En caso de no tener las versiones correspondientes o las dependencias mencionadas con anterioridad se recomienda el uso de los siguientes comandos para windows: 

       pip install django==5.1.2

       winget install Python.Python.3 --version 3.12.5

       pip install requests

       pip install virtualenv

       pip install PyMuPDF

       pip install pdf2docx


### Tercera entrega:

Se mantuvo la lógica principal del programa, mencionada hasta la entrega anterior, agregando los siguientes matices:

Se trabajo sobre la [HU de manejo de fuentes](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/issues/1#issue-3012606794), dejando en este caso listas las funcionalidades básicas. Se realizo el modelo de datos que se presentara a posteriori, así como también las interfaces necesarias para interactuar con la base de datos. En cuanto a la confección de resúmenes de fuentes, de momento se empleó gpt4all ya que facilita el acceso a IA de manera local, sin tener que tener dependencias de compiladores o paquetes de desarrollo en c++, lo cual genero problemas durante el desarrollo (Inicialmente se había optado por llama-cpp).

> _Con el fin de avanzar en otros objetivos funcionales se avanzo en la funcionalidad de fuentes. Pausando temporalmente el perfeccionamiento de la descarga de distintos tipos de archivos para el boletín._

1. Fuentes:
   1. Enlace (*String*): Contiene el acceso a los datos, en este caso links.
   2. Estado (*Int*): Contiene el estado de activación de la fuente asociada. En caso de valer 1 representaría que se encuentra activa. En caso de 0, la fuente se encuentra inhabilitada. Finalmente, de valer -1 la fuente se encontraría inhabilitada y aparte se requiere revisión de la misma (Se usa como flag).

2. Resúmenes:
   1. Fuente (*Int*): Clave foránea que relaciona el resumen a una fuente de información registrada.
   2. Temas clave (*String*): Lista de palabras clave que ayudaran a recorrer de forma mas eficiente y por ende encontrar las fuentes de forma optima.
   3. Resumen (*String*): Resumen completo realizado por la IA.
   2. Estado (*Int*): Permite saber si dicho resumen se mantiene o no activo, de esta forma se pueden deshabilitar fuentes que no convenga seguir utilizando.

> _La entidad de Resumen se realizo únicamente de forma conceptual, se espera que en la siguiente entrega se implemente a nivel de código._

Respecto al modelo de IA, se deben configurar las variables _'MODEL_DIR'_ y _'MODEL_NAME'_, contenidas en el archivo _'IA_utils.py'_. Dichas variables sirven para identificar los archivos del modelo empleado, por ahora _'Llama3'_, esto permite correr el motor de inteligencia artificial directamente dentro del equipo. Finalmente mencionar que se genero una vista intermedia, la cual permite testear la generación de resúmenes de forma mas sencilla. 

Debido a que se agregaron funciones relacionadas a IA, las dependencias cambiaron respecto a la versión anterior, agregando las siguientes:

       pip install gpt4all

       pip install huggingface_hub

       huggingface-cli download QuantFactory/Meta-Llama-3-8B-Instruct-GGUF


En cuanto a la ejecución del programa, se sigue con las mismas instrucciones mencionadas en la entrega anterior.

### Cuarta entrega:   

A partir de lo mencionado en los [concerns](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/wiki/Concern), se modifico la interfaz de la pagina mejorando así la navegación en la misma. Para lograr esto se generaron sub menús que permiten la agrupación y orden de las pantallas según temática. Lo mencionado se aplico utilizando la jerarquía de roles mencionada en [otros incisos](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/wiki/Avances-de-codigo#segunda-entrega). 

El otro concern que modifico nuestro diseño fue el relacionado a la generación de resúmenes y etiquetado de los mismos, el cual afecta de forma directa a [HU de manejo de fuente](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/issues/1), de momento se aplicaron los estados a nivel de base de datos, así como también la generación de nuevas etiquetas y recomendación ya existentes (con el fin de reducir la redundancia). Esto nos permite, a futuro, mejorar tanto en fiabilidad como rendimiento ya que permite tanto el control de contenidos utilizables por parte de los integrantes de FIA, así como también mejorar el rendimiento puesto que el algoritmo de iteración sobre fuentes se centrara en el análisis de etiquetas por sobre el texto completo. Se priorizo desarrollar sobre esta HU ya que creemos que tiene un impacto directo sobre el sistema final, incrementando la satisfacción sobre el mismo al ser netamente algo funcional. 
> _El nuevo a paso a paso se registro en el [comentario](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/issues/1#issuecomment-2868974727) de la HU correspondiente._

De forma practica se paso a lo siguiente:
1. Se ingresa el link de la fuente.
2. Se accede a la pantalla de generación de resúmenes. En esta se selecciona la fuente deseada y se adjunta el texto por resumir.
   > _De momento quedo de forma manual, se espera a futuro que el sistema sea capaz de scrapear dicho texto._
3. Se muestra por pantalla el resumen generado y se asocia el resumen a la fuente.
4. Una vez realizado esto se debe acceder a la pantalla de aprobación de resúmenes (control agregado para fiabilidad). En este punto se deben agregar las etiquetas que se quieran asociar al resumen, a su vez que realizar la habilitación del mismo (Se pueden asociar etiquetas pre establecidas o crear nuevas).
5. Ya con estas etiquetas se buscara implementar la iteración para seleccionar la fuente del boletín, así como también utilizarlas para facilitar la búsqueda en el sistema. 

**Ajustes derivados de las pruebas del Hito 3**

A partir de los resultados de las pruebas diseñadas e implementadas en el Hito 3, se identificaron y resolvieron los siguientes problemas:

1. Campo “Objetivo” vacío al editar requerimientos

    Se detectó que era posible dejar vacío el campo “Objetivo” al modificar un requerimiento. Para solucionarlo:

    - Se agregó una validación en la función evaluar_modificacion (ubicada en utils.py), que impide guardar requerimientos con el campo vacío.

    - Se modificó la plantilla editar_requerimientos_aux.html para mostrar un mensaje de advertencia y forzar al usuario a ingresar un texto válido.

    Esta modificación se realizó con el fin de evitar inconsistencias en la base de datos y asegurar que los requerimientos mantengan una descripción clara y completa.

2.  Texto demasiado extenso para la IA

    Se identificó un error cuando el texto a resumir era demasiado largo y excedía el límite de tokens que la IA puede procesar. Para resolver este problema:

    * Tokenización del texto:

    Se integró un tokenizer compatible (modelo Llama-2-7b-chat-hf) con el fin de contar los tokens del texto ingresado. Esto permite prevenir errores del modelo cuando el texto supera el límite de procesamiento.

    No fue posible utilizar el tokenizer oficial del modelo Meta-Llama-3-8B-Instruct-GGUF (modelo actualmente utilizado) debido a que requiere permisos especiales para su descarga.

    Para implementar esta funcionalidad se siguió un proceso muy similar al ya realizado en hitos anteriores para configurar el modelo de IA, donde también se definieron las variables MODEL_DIR y MODEL_NAME en el archivo IA_utils.py para permitir la carga del modelo localmente.

    De manera análoga, en esta oportunidad se incorporaron las variables TOKENIZER_DIR y TOKENIZER_FILES junto con los archivos necesarios para que el tokenizer funcione correctamente. Se creó además la función contar_tokens, usada por get_resumen, para verificar que el texto ingresado no supere los 2200 tokens (valor estimado en base a los 2048 tokens máximos del modelo real).

    * Modificaciones adicionales:

    Se adaptó la view resumir_texto para incorporar la lógica de validación de longitud del texto. Esta verificación se realiza antes de intentar generar el resumen. Si el número de tokens excede el umbral definido (2200 tokens), la función retorna un parámetro adicional al template que indica que el texto es demasiado largo.

    En consecuencia, se modificó la plantilla resumir_texto.html para que, al detectar ese parámetro, despliegue un mensaje de advertencia al usuario, informando que el texto ingresado supera la capacidad del modelo y que debe ingresar un contenido más abreviado. Esto se implementó para prevenir que el usuario envíe textos que causarían errores internos por exceder la cantidad máxima de tokens soportados por la IA.

    Esta decisión permite mantener la estabilidad del sistema frente a errores del modelo y entregar una experiencia de uso más robusta. Si bien podría procesarse el texto de otra forma (como dividirlo en partes), se optó por una solución simple y directa para esta etapa del proyecto, priorizando mantener un flujo claro para el usuario y prevenir fallos inesperados.


La ejecución del programa cambio a lo siguiente: 

       python -m venv venv

       venv\Scripts\activate 

> _Solo en caso de usar entornos virtuales. En caso de usar un sistema distinto a Windows traducir dichas instrucciones._

       pip install -r requirements.txt

       huggingface-cli download QuantFactory/Meta-Llama-3-8B-Instruct-GGUF

> _Luego de ejecutar esta instalación se recomienda el reinicio del equipo para evitar incompatibilidades con el paquete de la IA. En el caso del [paquete de instalación](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/blob/85707f890f6a4ca2b1194fe26b1fdf697de83994/djangoproject/requirements.txt), se encuentra en la carpeta raíz del proyecto_

Como se menciono anteriormente, si bien las rutas se configuraron de forma estandarizada, en caso de no reconocerla se recomienda lo siguiente: configurar las variables _'MODEL_DIR'_ y _'MODEL_NAME'_, contenidas en el archivo _'IA_utils.py'_.

### Quinta entrega:   
En esta entrega se continuo el trabajo de la [HU de fuentes](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/issues/1), para esto se fracciono el [séptimo paso de la historia de usuario](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/issues/1#issuecomment-2868975395), generando así niveles intermedios de trabajo necesarios para el logro de la implementación de la funcionalidad. Para ser consistentes con lo requerido por parte del cliente se agrego un [octavo paso](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/issues/1#issuecomment-2972903227).Al igual que ocurrió en el hito anterior a la hora de iterar sobre esta historia de usuario se vio lo infraestimado que estaba el desarrollo de la misma, puesto que no se habían tomado de forma eficiente los puntos intermedios de avance que son necesarios para lograr cada punto, tales son el caso de los puntos 6 y 7, que se subdividieron en cuatro y cinco tareas respectivamente. En lo que respecta a esto mismo se pudo implementar de forma completa el scraper, así como edición del mismo a través de la interfaz grafica. En cuanto al resumen como tal se agrego una capa de generación de chunks de texto para procesar los resúmenes, haciéndolo mas escalable para manejar volúmenes extensos de texto. 

Sobre el resumen se siguió puliendo la capa de fiabilidad mencionada en los [concerns](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/wiki/Concern), terminándose de desarrollar la capa de revisión de resúmenes, al agregarle un editor del mismo y uso de etiquetas preestablecidas (en otros resúmenes) o personalizadas. Posteriormente al apruebo del resumen se agrego una capa de edición de los mismos, permitiendo habilitar o deshabilitar los mismos, modificar las etiquetas o incluso el texto per se. Para implementar todo esto a nivel grafico se tuvo que revisar la tabla de Resumenes, modificándose el siguiente cambio:

[Resumenes:](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/wiki/Avances-de-codigo/_edit#tercera-entrega)

   4. Estado (*Int*): Permite saber si dicho resumen se mantiene o no activo, de esta forma se pueden deshabilitar fuentes que no convenga seguir utilizando. Puede adoptar los valores de -1, 0 o 1, tendiendo los siguientes significados de forma respectiva: Se realizo recién el resumen por lo que se debe revisar el texto generado; El resumen se encuentra inhabilitado para su uso en la generación de boletines; El resumen se encuentra habilitado para su uso en la generación de boletines.

> _Todo el resto de sus atributos se mantienen respecto a lo mencionado en entregas anteriores._

En cuanto a las dependencias, con el fin de implementar el scraper, se agrego _BeautifulSoup_ al archivo de [requirements.txt](https://github.com/Felipe-Duran-Alonso/INF225-2025-01-GRUPO15/blob/abad5d4146bf114911c9ba4a8ac96fc28fc72359/djangoproject/requirements.txt), por lo mismo las instrucciones de ejecución se mantienen respecto a la entrega anterior. 