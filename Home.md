# Especificaciones y aclaraciones sobre la base de datos por provincias Escovid19data

## Hospitalizados

La variable `hospitalized` mezcla valores acumulados y diarios. Esto es así porque la fuente de las comunidades autónomas uniproviniciales, y alguna otra comunidad, es la del [ISCIII](https://covid19.isciii.es/) que mezcla ambos valores. En el caso de Madrid y Galicia, por ejemplo ha pasado de ser datos acumulados, a ser datos del día, a volver a ser datos acumulados.

A la vista de [este gráfico que explora los datos de la variable `hospitalized`](https://code.montera34.com:4443/numeroteca/covid19/-/raw/master/img/spain/provincias/20200430/covid19_hospitalizados-provincia-log_ccaa.png) se aprecia que los datos son: 

- Acumulados para: Aragón, Andalucía, Astudias, Baleares, Cantabria, Ceuta?, Melilla?, Murcia, Navarra, La Rioja.
- De prevalencia para : Castilla-La Mancha, Castilla y León, C. Valenciana, Extremadura, País Vasco. 
- Mezcla acumulados-prevalencia para: Madrid.
- Sin datos: Canarias. Cataluña. Galicia.

# Por Comunidades autónomas

## Andalucía

2020.05.07. Informa @congosto: En la web de estadística de la Junta de Andalucía (https://www.juntadeandalucia.es/institutodeestadisticaycartografia/badea/informe/anual?CodOper=b3_2314&idNode=42348) se ha cambiado el formato. Hay tres cambios: 

1. Los confirmados pasan a ser confirmados PCR. 
1. Se añade una columna de confirmados totales y confirmados < 14 días. 
1. Por eso han interrumpido la serie temporal y han escondido el enlace.

## Aragón 

Datos de prevalencia en hospitales en Aragón. https://www.aragon.es/documents/20127/38742837/casos_coronavirus_hospitales.xlsx

## Canarias

Fuente de los datos: Consejería de Sanidad del Gobierno de Canarias.

Las cifras se actualizaron diariamente con datos correspondientes a las 20:00 horas del día anterior hasta el 18/05/2018. A partir del día 19/05/2020 el Gobierno de Canarias comenzó a notificar los casos del mismo día hasta las 14.00 horas.

Los casos publicados sólo incluyen los positivos por test PCR.

El día 06/04/2020 hubo un cambio metodológico: Los datos consolidados del día 05/04/2020 a las 20:00h son casos registrados en función del lugar de declaración y no al de residencia. Esto obedece a que hay personas que residen en una isla pero su tarjeta sanitaria está registrada en otra, lo que dificulta el procesamiento de los datos. Este día también presenta un desajuste de tres casos (acumulados) que «a la hora de cierre del informe no fue posible resolver» y que ya han quedado reflejados en el informe del 08/04/2020 (sobre el día 07/04/2020).

En los días 05/04/2020 y 06/04/2020 hay un desfase destacable en el número de casos nuevos, llegando a tener un valor negativo en algunas islas. Esto se debe a que los valores han cambiado y son en función del lugar de declaración y no al de residencia. Este criterio fue aplicado por la Dirección General de Salud Pública del SCS en el informe publicado el 06/04/2020.

Desde la Consejería de Sanidad del Gobierno de Canarias apuntan que no han tenido que modificar sus criterios de notificación ni difusión para adaptarlos a la nueva orden ministerial ya que, desde el primer momento, Canarias ha contado sus fallecidos tanto en centros hospitalarios como en centros residenciales o en domicilio, incluso cuando ha sido necesario se han hecho test post-mortem.

El día 15/05/2020 en La Palma y La Gomera se redujeron 1 y 2 casos, respectivamente, «debido a un reajuste en los domicilios de los pacientes contagiados», de ahí los valores negativos en la columna de nuevos casos. Todos ellos pasaron a ser asignados a Tenerife, según la Consejería de Sanidad del Gobierno de Canarias.

El 18/05/2020 fue el último día en el que se notificaron los datos recogidos hasta las 20.00 horas del día anterior, correspondiente al cierre de la estadística oficial que se envía cada día al Ministerio de Sanidad. De esta manera, el 18/05/2020 todavía fueron notificadas las cifras del día anterior (17/05/2020) hasta las 20.00h; sin embargo, a partir del 19/05/2020 las actualizaciones se comenzaron a cerrar a las 14.00 horas del mismo día. Por este motivo los datos correspondientes al 18/05/2020 no quedan reflejados.

Los casos nuevos de Gran Canaria y Lanzarote presentan unos valores negativos el día 20/05/2020. Esto se debe a un reajuste de la Dirección General de Salud Pública del SCS ante la imposibilidad de registrar el área de residencia de dichos pacientes.


## Cataluña

Los valores de fallecidos diarios se obtienen del powerBi siguiente, al menos hasta el 14.05.2020: https://app.powerbi.com/view?r=eyJrIjoiZTkyNTcwNjgtNTQ4Yi00ZTg0LTk1OTctNzM3ZGEzNWE4OTIxIiwidCI6IjNiOTQyN2RjLWQzMGUtNDNiYy04YzA2LWZmNzI1MzY3NmZlYyIsImMiOjh9

Por otro lado, el canal de comunicación de Salut: https://canalsalut.gencat.cat/ca/salut-a-z/c/coronavirus-2019-ncov/ emite Notas de Prensa diarias con el valor total acumulado de casos y fallecidos (positivos y sospechosos de forma separada). Se puede usar para contrastar datos (comparar los totales).

El PowerBi tiene la ventaja de tener el histórico de casos por dia y el inconveniente de que consolida datos (se introducen valores en fechas antiguas) por lo que se necesita una revisión del histórico de todos los datos de días anteriores de cada Región Sanitaria.
Este Powerbi es la única fuente que tenemos que nos ofrece el histórico de los fallecidos. Los ofrece por región sanitaria y hay que agregar las diferentes regiones para tener los totales por provincias.

El PowerBi ha sufrido varias modificaciones durante el mes de Mayo:
- La Región Sanitaria de Barcelona se separó en tres: Barcelona Ciutat, Metropolità Sud i Metropolità Nord.
- Los casos positivos se separaron en tres: positivos por PCR + positivos epidemiológicos + positivos por test rápido.
- Los 4 tipos de casos (los 3 anteriores + sospechosos) pasan a ser un total. Nos imposibilita la captura de datos.

Desde de la fecha del 14 de mayo se decide capturar los datos de las notas de prensa. El incremento diario se supone que es en la fecha del último día (sin consolidación de datos).

## Castilla y León
Hemos estado incluyendo los datos manualmente, desde la página de [datos abiertos de la Junta de Castilla y León](https://analisis.datosabiertos.jcyl.es/pages/coronavirus/). Para automatizar la tarea se pueden descargar los datos en formato CSV:
 * conjunto de datos de casos confirmados, nuevos casos, altas y fallecimientos. [CSV](https://analisis.datosabiertos.jcyl.es/explore/dataset/situacion-epidemiologica-coronavirus-en-castilla-y-leon/download/?format=csv&timezone=Europe/Madrid&lang=en&use_labels_for_header=true&csv_separator=%3B) | [JSON](https://analisis.datosabiertos.jcyl.es/explore/dataset/situacion-epidemiologica-coronavirus-en-castilla-y-leon/download/?format=json&timezone=Europe/Madrid&lang=en)
 * conjunto de datos de hospitalizados, altas y fallecimientos por hospitales. [CSV](https://analisis.datosabiertos.jcyl.es/explore/dataset/situacion-de-hospitalizados-por-coronavirus-en-castilla-y-leon/download/?format=csv&timezone=Europe/Madrid&lang=en&use_labels_for_header=true&csv_separator=%3B) | [JSON](https://analisis.datosabiertos.jcyl.es/explore/dataset/situacion-de-hospitalizados-por-coronavirus-en-castilla-y-leon/download/?format=json&timezone=Europe/Madrid&lang=en)

Del segundo conjunto de datos se pueden sacar los datos de hospitalizaciones diarias en planta y en UCI. Los datos vienen desagregados por hospital, así que hay que sumar los hospitales de cada provincia (en los casos de Burgos, León y Valladolid) para obtener el total por provincia.

Los valores totales por provincia de altas y fallecimientos son iguales en ambos conjuntos de datos, aunque en el segundo se dan desagregados por hospital con lo que es más rápido sacarlos del primero.

## Comunidad Valenciana
Hemos añadido hasta ahora los datos de las provincias de la Comunidad Valenciana, transcribiendo los valores que se publican en [las notas de prensa que publica a diario la Consejería de Salud](https://www.gva.es/es/inicio/area_de_prensa/ap_notas_prensa?zona=21&idioma=ES&tipoContenido=26&busquedadescripcion=Coronavirus|covid19|covid-19&busquedacategoria=0&busquedaorganismo=3.07&busquedafechaini=&busquedafechafin=&botonBuscar=Buscar).

A mediados de mayo de 2020 han cambiado la manera de dar las cifras de CASOS DETECTADOS. Antes el total de casos detectados por cada provincia incluía PCR y test rápido. Ahora sólo incluye los PCR. Y luego dan el total regional incluyendo test rápidos

## Extremadura

**¿Qué pasa con Extremadura entre el 27 y el 28 de abril?** Hay un salto en los confirmados que indica que algo falla. La razón es que la Junta de Estremadura estuvo dando cifras de casos confirmados por PCR y test hasta que hace unos días decidió publicar sólo PCR. En la base de datos del ISCIII están las dos cifras, pero como no viene por provincias no hemos podido ajustar la serie.

## Galicia

[Ver documento auxiliar](https://docs.google.com/document/d/12wkE0w1kdBHdwkj6AhPc0VnSQHgP_zz5rcVTyqng5y8/edit#heading=h.3bq8728zg1r0) hasta que lo traslademos a esta wiki.

## Madrid

Hay un repositorio que mantiene [@alfonsotwr](https://mobile.twitter.com/alfonsotwr) con datos de Madrid https://github.com/alfonsotwr/snippets/blob/master/covidia-cam/madrid-series.csv Esperamos poder alimentar la base de datos con ello en breve, sobre todo el número diario de personas hospitalizadas.




