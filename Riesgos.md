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

**3. Medidas de mitigación:**


|    Impacto     |    Probabilidad de ocurrencia     |    Estado del riesgo     |     
| ------------- | ------------- | ------------- |
| | | |


## Alto nivel de centralización. 
**1. Descripción:**

**2. Objetivo al que impacta:**

**3. Medidas de mitigación:**


|    Impacto     |    Probabilidad de ocurrencia     |    Estado del riesgo     |     
| ------------- | ------------- | ------------- |
| | | |
