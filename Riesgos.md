## Veracidad de la información plasmada en el boletín. 
**1. Descripción:**
Que el boletín resultante mediante la IA no cumpla con los estándares de calidad mínimos o incluso que de resultados erróneos. 

**2. Objetivo al que impacta:**
A la funcionalidad principal del sistema (generación automatizada de un boletín, sujeto a requerimientos).

**3. Medidas de mitigación:**
Realizar una cantidad de pruebas suficientes, basándose en casos conflictivos. Tomando en cuenta distintos escenarios.

|    Impacto     |    Probabilidad de ocurrencia     |    Estado del riesgo     |     
| ------------- | ------------- | ------------- |
| Alto | Media | No activo |

_Debido a que, de momento, no se ha seleccionado un motor de IA acorde al problema la probabilidad de ocurrencia se eligió de forma arbitraria ya que podría variar según el modelo adoptado._

## Mal funcionamiento debido al manejo de archivos.
**1. Descripción:**
Se ralentiza el funcionamiento del sistema en general debido al manejo de archivos potencialmente pesados en una base de datos relacional. En este caso serian archivos pdf. 

**2. Objetivo al que impacta:**
Afecta a la responsividad del sistema, ya que el cliente enfatizo en la necesidad de obtener un sistema mas bien eficaz que efectivo. 

**3. Medidas de mitigación:**
Implementar una base de datos no relacional para el almacenamiento de archivos, por ejemplo: MongoDB.

|    Impacto     |    Probabilidad de ocurrencia     |    Estado del riesgo     |     
| ------------- | ------------- | ------------- |
| Medio | Media | No activo |

_Se evaluara si efectivamente el riesgo es real, ya que en algunos casos lo que se guarda en el atributo es el path y no el binario. En caso de darse el caso el riesgo se vería como abordado._

## Baja seguridad de datos. 
**1. Descripción:**
La base de datos no tiene implementada medidas de seguridad que aseguren la data, frente a externos.

**2. Objetivo al que impacta:**
Integridad de los datos, especialmente la durabilidad de los boletines.

**3. Medidas de mitigación:**
Aplicar medidas de encriptación o alojar los datos de forma externa al sistema (sistemas de cloud). 

|    Impacto     |    Probabilidad de ocurrencia     |    Estado del riesgo     |     
| ------------- | ------------- | ------------- |
| Medio | Baja | No activo |


## Alto nivel de centralización. 
**1. Descripción:**
No se tiene separación en los responsables de las funciones del sistema. Al estar todo junto se hace vulnerable, tanto datos, como web y modelo de IA.

**2. Objetivo al que impacta:**
Seguridad general del sistema. 

**3. Medidas de mitigación:**
Usar servicios externos, separando las responsabilidades del sistema. Dejando así de tener la responsabilidad cargada en un solo nodo. 

|    Impacto     |    Probabilidad de ocurrencia     |    Estado del riesgo     |     
| ------------- | ------------- | ------------- |
| Alto | Media | Activo pero no mitigado |


## Ordenamiento de riesgos.

|    Riesgo     |    Exposición     |    
| ------------- | ------------- |
| **Veracidad de la información plasmada en el boletín** | Impacto alto, Probabilidad media -> **Medio alto** |
| **Mal funcionamiento debido al manejo de archivos** | Impacto medio, Probabilidad media -> **Medio** |
| **Baja seguridad de datos** | Impacto medio, Probabilidad baja -> **Medio bajo** |
| **Alto nivel de centralización** | Impacto alto, Probabilidad media -> **Medio alto** |

_En base a lo expuesto, el orden para abordar los riesgos será:_ 
<br>_1. Veracidad de la información plasmada en el boletín_
<br>_2. Alto nivel de centralización_
<br>_3. Mal funcionamiento debido al manejo de archivos_
<br>_4. Baja seguridad de datos_