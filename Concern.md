Se identificaron 3 puntos principales, en base a lo mencionado por el cliente a lo largo del desarrollo:

<table>
  <tr>
    <th>Atributo de calidad.</th>
    <th>Concern.</th>
    <th>Decisión de Arquitectura.</th>
  </tr>
  <tr>
    <td>Rendimiento</td>
    <td>Reducción del tiempo de generación de los contenidos.</td>
    <td>1. Uso de algoritmos eficientes de Scrapeo de fuentes. <b><i>Usar paralelización.</i></b>
    <br>2. Emplear modelos de IA rápidos en cuanto a la generación. <b><i>Aprovechar el uso de GPU (en este caso, gpt4all permite elegir el dispositivo de hardware).</b></i>
    <br>3. Algoritmos de selección de información para tomar o no resúmenes de fuentes. <b><i>Usar etiquetados en los resúmenes e implementar la iteración y selección de estas.</b></i></td>
  </tr>
  <tr>
    <td>Fiabilidad</td>
    <td>Acceso a información confiable generada a partir del sistema (Resúmenes y boletines).</td>
    <td>1. Implementar marcas para inhabilitar dicha información generada por el sistema.<b><i> Flag dentro de la base de datos.</b></i>
    <br>2. Agregar un control humano (revisión), el cual concluya en el uso o desuso de la información. <b><i>Agregar pantalla que permita el acceso e intervención sobre las mismas.</b></i></td>
</tr>
  <tr>
    <td>Usabilidad</td>
    <td>Facilidad de acceso y gestión de contenidos (Boletines).</td>
    <td>1. Implementación de mas facilidades para acceso al usuario externo (interfaces con acceso limitado, lo hace mas ágil).<b><i> Intervenir a través de los roles dentro del sistema.</b></i>
    <br>2. Agregar funciones de gestión de contenidos, basado en los roles implementados. <b><i>Agregar una tabla con funcionalidades que permitan ser modificadas.</b></i></td>
  </tr>
</table>

> _Notar que se indica en negrita la implementación como tal asociada la decisión de arquitectura._

En base a esto, se detallan los mencionados: 

**Reducción del tiempo de generación de los contenidos.**

Explicación: 
* El cliente expresó que actualmente al trabajar de forma manual el tiempo de demora en generar todo el contenido es alto. Por tanto, quiere disminuir ese tiempo mediante la automatización.  

Impactos: 
* Se encapsuló la lógica de generación de contenido por IA en un módulo separado, invocado desde vistas específicas de Django, lo que permite reutilizarla y mantener bajo acoplamiento.
Para el scrap se seguiría la misma lógica, un módulo independiente que permita extraer fuentes de forma eficiente.
Y por último, introducir lógica de decisión para usar resúmenes ya existentes si están disponibles, evitando generación innecesaria.


**Acceso a información confiable generada a partir del sistema.**

Explicación: 
* FIA es una agencia del Ministerio de Agricultura , y el contenido que publica puede  ser usado como referencia por instituciones del estado, medios de comunicación o actores del sector agroalimentario. Por tanto, es fundamental que la información generada automáticamente por el sistema sea precisa, confiable y esté libre de errores. 

Impacto: 
* Se agrega una etapa de validación humana, donde un usuario con rol autorizado (por ejemplo, bibliotecóloga) se encarga de revisar si el contenido generado esta correcto o no. 
Además, se agregaran etiquetas o marca de confiabilidad que estén asociadas a cada contenido generado por el sistema con el fin de clasificar si es de calidad o no. Permitiendo inhabilitar la publicación del mismo.


**Facilidad de acceso y gestión de contenidos (Boletines).**

Explicación: 
* El sistema será usado por distintos tipos de usuarios, incluyendo personal interno de FIA y usuarios externos que solo necesitan acceder a ciertos contenidos. Para asegurar una experiencia fluida y evitar errores, se necesita que la interfaz sea clara, sencilla y adecuada al perfil de cada usuario. Implicando que los usuarios solo deban ver e interactuar con lo que les corresponda según su rol.
	
Impacto: 
* Diseño de interfaces diferenciadas por tipo de usuario de tal forma de restringir el acceso a ciertas funciones según el rol. Por ejemplo, visualización del contenido para externos y gestión completa para usuarios internos.
Además, se busca el implemento de una gestión basada en roles, integrando esta lógica en la estructura del sistema para condicionar el acceso a vistas, contenidos y funcionalidades.

Finalmente, comparando con el diseño ya implementado en el desarrollo, se percibe lo siguiente:

<table>
<tr>
  <th>Concern</th>
  <th>Decisión</th>
  <th>Estado</th>
</tr>
<tr>
  <td rowspan="4">Reducción del tiempo de generación de los contenidos.</td>
  <tr><td>Uso de algoritmos eficientes de Scrapeo de fuentes. </td><td>No implementado.</td></tr>
  <tr><td>Emplear modelos de IA rápidos en cuanto a la generación. </td><td>Implementado.</td></tr>
  <tr><td>Algoritmos de selección de información para tomar o no resúmenes de fuentes.</td><td>No implementado.</td></tr>
</tr>
<tr>
  <td rowspan="3">Acceso a información confiable generada a partir del sistema (Resúmenes y boletines).</td>
  <tr><td>Implementar marcas para inhabilitar dicha información generada por el sistema.</td><td>Implementado.</td></tr>
  <tr><td>Agregar un control humano (revisión), el cual concluya en el uso o desuso de la información. </td><td>No implementado.</td></tr>
</tr>
<tr>
  <td rowspan="3">Facilidad de acceso y gestión de contenidos (Boletines).</td>
  <tr><td>Implementación de mas facilidades para acceso al usuario externo (interfaces con acceso limitado, lo hace mas ágil).</td><td>Implementado.</td></tr>
  <tr><td>Agregar funciones de gestión de contenidos, basado en los roles implementados.</td><td>Implementado parcialmente.</td></tr>
</tr>
</table>

Según lo expuesto, se detallan las implicancias de la implementación de cada concern:

1. **Reducción del tiempo de generación de los contenidos.**
   * **Uso de algoritmos eficientes de Scrapeo de fuentes:** De momento, al no verse implementado el algoritmo no se ve afectado, por lo mismo a la hora de realizarlo se debería realizar un proceso paralelo, para no interferir con la ejecución del sistema, el cual se encuentre implementado pensando en paralelización. Por ejemplo, seleccionar las fuentes a scrapear y generar una hebra asociada a cada una. 
   * **Emplear modelos de IA rápidos en cuanto a la generación:** Como se vio reflejado en la entrega anterior (Hito 3), ya nos decantamos por dicha librería lo cual facilitaría la adaptabilidad a dicho requerimiento. Lo único que se vería alterado es que se debería pasar la ejecución a la GPU, ya que de momento se asocio la tarea a la CPU.
   *  **Algoritmos de selección de información para tomar o no resúmenes de fuentes:** Se deberá desarrollar un algoritmo el cual permita generar etiquetas asociadas al resumen generado. Una vez se almacene dicho resumen en la base de datos contará con sus etiquetas respectivas en otro atributo, lo cual permitirá a la hora de seleccionar una fuente revisar las etiquetas antes que el resumen completo. De otra forma seria que a la hora de aprobar o no un resumen la persona encargada de aprobarlo sea quien le asocie las etiquetas respectivas, ya sea una ya establecida o una personalizada. 
2. **Acceso a información confiable generada a partir del sistema (Resúmenes y boletines).**
   * **Implementar marcas para inhabilitar dicha información generada por el sistema:** A nivel de base de datos, en el caso de la tabla ya implementada para boletines, como para el diseño de la tabla para resúmenes, ya se conto con un atributo el cual refiere a la inhabilitación o habilitación de la información. Siendo su valor inicial el de inhabilitación del contenido, lo cual fuerza a la aprobación por parte de un integrante autorizado de FIA. 
   * **Agregar un control humano (revisión), el cual concluya en el uso o desuso de la información:** A partir de los atributos ya incluidos, se deberá generar una vista la cual permita acceder a todo el contenido inhabilitado y gestionar su estado, alterando la visibilidad o uso de los mismos contenidos.
3. **Facilidad de acceso y gestión de contenidos (Boletines).**
   * **Implementación de más facilidades para acceso al usuario externo (interfaces con acceso limitado, lo hace más ágil):** Si bien ya se implementó, se buscará pulir la interacción con el usuario externo. De momento ya se desarrollo el funcionamiento de los roles, lo cual permitió acotar su contenido, pero se deberían modificar dichas vistas para hacer más amena la interacción con el usuario.
   * **Agregar funciones de gestión de contenidos, basado en los roles implementados:** De momento ya se implemento una vista la cual permitirá, únicamente al administrador, gestionar ciertos matices del sistema, a lo cual se debería agregar una tabla de gestión de contenidos modificables. Se podría plasmar a través de una tabla en la base de datos que contenga y cada registro la funcionalidad a modificar con su estado asociado. Para esto tendremos que modelar dicha tabla con sus atributos.
 