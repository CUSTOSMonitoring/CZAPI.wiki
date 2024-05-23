Welcome to the CZAPI wiki!

# Español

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

# English

This application is under development and was designed to generate calls to the Zabbix API in a simple way from the command line.

Goals
From the command line complete 
* flags 
* possible parameter values
> * validate codes and understand the correspondence between code and string
> * when the value of a parameter is an object, construct the object guiding the user by complying with the completion rules

Currently the functions tested to be the most used are get

# Known issues 
* Error in assembling the JSON for the call
> * The parameter name may be repeated in the function definition file
> * To find it ask for the help of the parameters, when it appears duplicate, that is the problem
>>* **Solution**
>>* edit the file and remove the duplicate
