Esta es una guía para explciar cómo correr los scripts de Escovid19data.

Los datos se descargan de múltiples fuentes. Tanto los descargados automáticamente de repositorios de datos abiertos como los que se recopilan manualmente en una hoja de cálculo online compartida son luego procesados con este [script de R](https://code.montera34.com:4443/numeroteca/covid19/-/blob/master/analysis/process_spain_provinces_data.R) en otro repositorio. 

# Instalación

##  Necesitas tener instalado

* Git
* R
* Rstudio con las diversas librerías que se indican al principio de cada script

## Clonar repositorios en el mismo directorio

Necesitas tener instalado estos dos repositorios:

* https://code.montera34.com/numeroteca/covid19
* https://github.com/montera34/escovid19data

`/covid19` es la cocina de los datos y `/escovid19data` donde se publican.

En `/covid19` también se generan todos los gráficos que se peuden ver en la web https://lab.montera34.com/covid19/


Para clonar con git los repositorios usa:

`git clone https://code.montera34.com/numeroteca/covid19.git`

`git clone https://github.com/montera34/escovid19data.git`

El primero trardará un rato, pesa más de 25GB.

Deberían quedar los dos en el mismo directorio:

/escovid19data

/covid19

# Captura datos

1. Abre el proyecto de Rstudio de `/covid19`. Tienes que abrir el archivo /covid19.Rproj desde Rstudio.
1. Una vez en el proeyecto abre el archivo `/analysis/process_spain_provinces_data.R`. 
1. Seleccionar todo el código y... ctrl + enter (ejecuta) o pulsa el botón Run de Rstudio. El script irá descargando los diferenes datos de las diversas fuentes e integrándolos todos en una única base de datos.

Cosas no automatizadas: las descargas de datos de Andalucía y Cantabria, que da problemas de certificados y debemos descargar desde el navegador.
Tampoco está automatizado el procesado de datos de las vacunaciones 


## Mejoras

Estamos evaluando reestructurar y optimizar el código así como construir un dashboard en Shiny. Un dashboard que permitiría "ir hacia artás en el tiempo" para ver cómo estaban los datos en un determinado momento. Un dahshboard o dashboards.
Algo que se puede hace ahora, lo de viajar al pasado, viendo las versiones anteriores de los gráficos en PNG pero que no parece la mejor de las soluciones. 
Estamos ampliando el equipo y viendo si troceando el código es más fácil poder colaborar.

Empieza instalando lo que hay y vemos.

Para poder colaborar necesitarás cuenta en el gitlab de montera34 (https://code.montera34.com) y en github.com.





