Welcome to the CZAPI wiki!

Esta aplicación está en desarrollo y fue ideada para generar las llamadas a la API de Zabbix de forma sencilla desde la línea de comandos.

Objetivos
Desde la linea de comandos completar 
* banderas 
* valores posibles de parametros
> * validar codigos y entender la correspondencia entre codigo y string
> * cuando el valor de un parametro sea un objeto, construir el objeto guiando al usuario cumplindo las reglas de completar

Actualmente las funciones probadas por ser las más utilizadas son las get

# Problemas conocidos 
* Error en el armado del JSON para la llamada
> * Puede que este repetido el nombre del parámetro en el archivo de definición de las funciones
> * Para encontrarlo preguntar por la ayuda de los parámetros, cuando aparezca duplicado, ese es el problema
>>* **Solución**
>>* editar el archivo y eliminar el duplicado
