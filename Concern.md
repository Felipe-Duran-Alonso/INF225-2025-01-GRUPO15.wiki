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
    <td>1. Uso de algoritmos eficientes de Scrapeo de fuentes. 
    <br>2. Emplear modelos de IA rápidos en cuanto a la generación.
    <br>3. Algoritmos de selección de información para tomar o no resúmenes de fuentes.</td>
  </tr>
  <tr>
    <td>Fiabilidad</td>
    <td>Acceso a información confiable generada a partir del sistema (Resúmenes y boletines).</td>
    <td>1. Implementar marcas para inhabilitar dicha información generada por el sistema.
    <br>2. Agregar un control humano (revisión), el cual concluya en el uso o desuso de la información.</td>
</tr>
  <tr>
    <td>Usabilidad</td>
    <td>Facilidad de acceso y gestión de contenidos (Boletines).</td>
    <td>1. Implementación de mas facilidades para acceso al usuario externo (interfaces con acceso limitado, lo hace mas ágil).
    <br>2. Agregar funciones de gestión de contenidos, basado en los roles implementados.</td>
  </tr>
</table>

En base a esto, se detallan los mencionados: 

**Reducción del tiempo de generación de los contenidos.**

**Acceso a información confiable generada a partir del sistema.**

**Facilidad de acceso y gestión de contenidos (Boletines).**


Finalmente, comparando con el diseño ya implementado en el desarrollo, se percibe lo siguiente

<table>
<tr>
  <td>Concern</td>
  <td>Decisión</td>
  <td>Estado</td>
</tr>
  <td>Reducción del tiempo de generación de los contenidos.</td>
  <td rowspan="2">Uso de algoritmos eficientes de Scrapeo de fuentes. </td>
  <td rowspan="2">Emplear modelos de IA rápidos en cuanto a la generación. </td>
  <td rowspan="2">Algoritmos de selección de información para tomar o no resúmenes de fuentes. </td>
</table>