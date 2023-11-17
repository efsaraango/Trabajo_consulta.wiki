Descripción:
La regla de Simpson es un método de integración numérica que aproxima la integral definida de una función mediante la predicción de segmentos de parábolas. En lugar de utilizar rectángulos (como en la regla del trapecio), la regla de Simpson utiliza parábolas para proporcionar una mejor aproximación de la curva de la función.

Este método establece lo siguiente 

![Captura de pantalla 2023-11-16 145819](https://github.com/efsaraango/Trabajo_consulta/assets/38107841/84c85a2d-2d91-4202-bc69-39bace9b7e26)
 
Para obtener x el punto medio entre los límites=

![Captura de pantalla 2023-11-16 151711](https://github.com/efsaraango/Trabajo_consulta/assets/38107841/accfa100-2d01-43e5-9187-7adfdacec8ad)

Un ejemplo de aproximación es el siguiente:

![Captura de pantalla 2023-11-16 152717](https://github.com/efsaraango/Trabajo_consulta/assets/38107841/1a8ef867-26c7-4ae0-a0f3-c660a3ee7860)

# Resolución en SCALA

Crearemos una función llamada "**integracion**" en Scala para poder calcular el aproximado de cualquier función f(x)

Tomando en cuenta el ejemplo anterior, el resultado que se obtiene es de tipo Double (real), se debe programar la funcion "integracion" para que regrese un valor de tipo Double

![Captura de pantalla 2023-11-16 145819](https://github.com/efsaraango/Trabajo_consulta/assets/38107841/966705bc-c0f2-443f-937d-2df5847376d6)

Tamando como referencia la formula general de