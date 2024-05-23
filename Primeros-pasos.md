# Comenzado

## prerequisito 
1. Actualizar el soft de consola:
> sudo apt update<br>
> sudo apt upgrade
2. Clonar/actualizar el repositorio
> git clone https://github.com/CUSTOSMonitoring/CZAPI.git<br>
> git pull

Es un repositorio relativamente nuevo con algún inconveniente
Necesitamos ejecutar 
> chmod +x ZAPI <br>
> mkdir Conexiones

Instalar jq para procesar el resultado que se obtiene de Zabbix:
> sudo apt install jq

### Configuración inicial
**Cada vez que vayamos a utilizar el aplicativo**
Para preparar el entorno de trabajo, desde el directorio del git ejecutar:
> . SetEnvironment

#### Para poder utilizar el comando es necesario generar un archivo de configuración o conexión

Para esto:
1. Ir al directorio del git Ejecutar 
> . SetEnvironment
2. Ejecutar ZAPI -C  (va a tomar el archivo por defecto ZAPI.zapi)
3. Selecionar _7) Descripción_
> Ingresar una descripción
4. Selecionar 12) URL
> Ingresar la URL del Frontend de Zabbix (Ej: http://192.168.3.129 , http://micia.zabbix.com.uy)
5. API Token
> Generar en el Zabbix Frontend un API token 
> Seleccionar _14) authtoken_
> Ingresar el token
6. Seleccionar el archivo de 
> _5) DEF_FUNC_ 
Por lo general este archivo va a depender de la versión de la API y va a estar (sugerencia) en Definiciones/NroVers/APIDefFunc.json
> Idem _15) format_ (Definiciones/NroVers/TradZAPI.json) y _16) libreria_ (Definiciones/NroVers/lib)
7. Seleccionar 1) SALIR y seguir las instrucciones

### Llamando a las funciones

1. ZAPI-c ArchConf `<TAB><TAB>`
> el -c le dice de que archivo leer la dirección del FE y demás cosas que configuramos en la configuración inicial
> el autocompletar nos va a dar las banderas posibles y las funciones definidas
2. ZAPI-c ArchConf HostGet `<TAB><TAB>`
> el autocompletar nos va a dar los parámetros que podemos pasarle a la función
3. ZAPI-c ArchConf HostGet hostids=25,32
> recupera los hosts con ids 25 y 32
4. ZAPI-c ArchConf HostGet hostids=?
> muestra la descripción de el parámetro 

# Started

## prerequisite 
1. Update the console software:
> sudo apt update<br>
> sudo apt upgrade
2. Clone/update the repository
> git clone https://github.com/CUSTOSMonitoring/CZAPI.git<br>
> git pull

It is a relatively new repository with some drawbacks
we need to execute 
> chmod +x ZAPI <br>
> mkdir Connections

Install jq to process the result obtained from Zabbix:
> sudo apt install jq

### Initial setup
**Every time we are going to use the application**
To prepare the working environment, from the git directory execute:
> . SetEnvironment

#### In order to use the command it is necessary to generate a configuration or connection file

For this:
1. Go to the git Run directory 
> . SetEnvironment
2. Run ZAPI -C (it will take the default ZAPI.zapi file)
3. Select _7) Description_
> Enter a description
4. Select 12) URL
> Enter the URL of the Zabbix Frontend (Ex: http://192.168.3.129, http://micia.zabbix.com.uy)
5.API Token
> Generate an API token in the Zabbix Frontend 
> Select _14) authtoken_
> Enter the token
6. Select the file 
> _5) DEF_FUNC_ 
Generally this file will depend on the version of the API and will be (suggestion) in Definitions/NroVers/APIDefFunc.json
> Idem _15) format_ (Definitions/NroVers/TradZAPI.json) and _16) library_ (Definitions/NroVers/lib)
7. Select 1) EXIT and follow the instructions

### Calling functions

1. ZAPI-c ArchConf `<TAB><TAB>`
> -c tells it from which file to read the FE address and other things that we configured in the initial configuration
> autocomplete will give us the possible flags and the defined functions
2. ZAPI-c ArchConf HostGet `<TAB><TAB>`
> autocomplete will give us the parameters that we can pass to the function
3. ZAPI-c ArchConf HostGet hostids=25,32
> retrieves hosts with ids 25 and 32
4. ZAPI-c ArchConf HostGet hostids=?
> shows the description of the parameter