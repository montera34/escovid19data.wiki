(Actualizado: 07/12/2020)

Si has llegado hasta aquí, podrás encontrar algunas ideas sobre:

1. [Los fallecidos son material sensible](#los-fallecidos-son-material-sensible)
2. [¿Qué fallecidos se están contando: a nivel nacional (I)?](#2)
3. [¿Qué fallecidos se estan contando a nivel autonómico y provincial: escovid19data?](#3)
4. [¿Son fiables los datos de fallecidos en escovid19data?](#4)
5. [Comparación de los datos de escovid19data con los de Sanidad](#5)
6. [¿Por qué hay discrepancias en algunas CCAA (Cataluña, Madrid, País Vasco, Castilla y León)](#6)
7. [(En el futuro): las extrapolaciones con otras fuentes nacionales de fallecidos](#7)

# 1. Los fallecidos son material sensible

El número de fallecidos por Covid en España es, sin duda, el dato más sensible de la pandemia en el país. Y, como todos los datos, ha sido empleado para múltiples usos: unos mejores, y otros, mejorables.

Sin ir más lejos, en la primera ola, existieron serias dudas sobre [cómo se estaban contando los fallecidos en España](https://maldita.es/maldita-te-explica/2020/04/17/datos-muertos-coronavirus-recuento/). En España, el criterio "oficial" era, y es, contar solo los casos expresamente identificados (mediante una prueba, ya sea un PCR o un test de antígenos).

Por su parte, la OMS estableció unos criterios para contar el [número de casos por Covid-19](https://www.newtral.es/factcheck-pedro-sanchez-fallecidos-coronavirus-oms-echo/20200714/), incluyendo además los casos "sospechosos"

Pero, no solo en España, sino en muchos otros países, la [forma de contar los fallecidos](https://maldita.es/maldita-te-explica/2020/04/17/datos-muertos-coronavirus-recuento/)] es diferente.



A continuación, se muestran las distintas fuentes, indicando con un número entre corchetes (por ejemplo, [1]) la primera referencia a cada una de ellas.

<a name="2"></a>
# 2. ¿Qué fallecidos se están contando: a nivel nacional (I)? 

En España, existen **varias fuentes sobre** (no solo) el número de **fallecidos**. A nivel nacional, la más conocida es el ya clásico **informe diario** (de lunes a viernes) del **Ministerio de Sanidad** (**Sanidad**  **[1]**), y en concreto, del CCAES.  Se ofrece en formato PDF (por ejemplo, el [informe del 29 de noviembre de 2020](https://www.mscbs.gob.es/profesionales/saludPublica/ccayes/alertasActual/nCov/documentos/Actualizacion_260_COVID-19.pdf)).

Ese informe se elabora así, según el propio Ministerio:

> El presente informe se ha realizado con los datos individualizados notificados por las CCAA a la Red Nacional de Vigilancia Epidemiológica (al sistema SiViEs). Se incluyen los casos [...] que [...] fallecieron con diagnóstico clínico de COVID-19, de acuerdo a las definiciones de
caso vigentes en cada momento. Cualquier futura actualización que realicen las CCAA quedarán reflejadas en los informes diarios. 

Eso significa:

- que esos datos solo se dan **por comunidades autónomas** (CCAA).
- que solo se tienen en cuenta los **casos confirmados** (¿previamente?) como COVID-19.
- que esos datos **se comunican por las CCAA** (CCAA), [de forma individualizada](https://cnecovid.isciii.es/covid19/#documentaci%C3%B3n-y-datos), a RENAVE, la Red Nacional de Vigilancia Epidemiológica que comparten Sanidad y las CCAA (mediante el SiViEs)
- y que esos datos pueden cambiar (si las CCAA lo actualizan en el SiViEs en días posteriores).

Por otra parte, Sanidad ha ido ofreciendo históricos sobre el número de fallecidos, por CCAA:
* durante meses, lo ofrecía justo a continuación de los datos de fallecidos [2], mediante un [enlace](https://www.mscbs.gob.es/profesionales/saludPublica/ccayes/alertasActual/nCov-China/documentos/Fallecidos_COVID19.xlsx) desde el [informe diario](https://www.mscbs.gob.es/profesionales/saludPublica/ccayes/alertasActual/nCov/documentos/Actualizacion_253_COVID-19.pdf), junto a los datos de fallecidos (al final de la página 5, normalmente). 
 
* y desde el 19 de noviembre de 2020, Sanidad ha integrado un fichero histórico actualizado (se supone) en [formato CSV](https://www.mscbs.gob.es/profesionales/saludPublica/ccayes/alertasActual/nCov-China/documentos/Datos_Casos_COVID19.csv) que también incluye, junto al número de fallecidos, el número de casos, de hospitalizados y de personas en la UCI. Se puede encontrar ese enlace al final de la explicación inicial del PDF, página 1.

Es decir, el PDF original ofrece una foto diaria que podría luego variar, si se revisaba ese fichero histórico, al cmabo de unos días.

<a name="3"></a>
# 3. Qué fallecidos se estan contando a nivel autonómico y provincial: escovid19data

La información de Sanidad proviene de las CCAA, pero solo ofrece datos a este nivel de agregación. Es decir, que compara la realidad de toda una CCAA (ya sea Andalucía o La Rioja), pero no desagrega por provincias.

Esa información es ofrecida en cada CCAA, de forma distinta y diversa. De ahí surgió **[escovid19data](https://github.com/montera34/escovid19data)**, que recoge los **datos** directamente de **cada CCAA**, **a diario y por provincia**, incluyendo el [número de fallecidos](https://lab.montera34.com/covid19-r/reports/tablas-escovid19data.html#fallecidos) (entre otros datos). 

A partir de esos datos, [@numeroteca](http://twitter.com/numeroteca), además de coordinar , actualiza diariamente [un sitio web con numerosos recursos](https://lab.montera34.com/covid19/) basados en estos datos, Por ejemplo:

1. Mediante **tablas por CCAA** de: 

- [Fallecidos por día](https://lab.montera34.com/covid19-r/reports/tablas-escovid19data.html#por-comunidades-aut%C3%B3nomas)

- [Media de fallecidos en los últimos 7 días](https://lab.montera34.com/covid19-r/reports/tablas-escovid19data.html#por-comunidades-aut%C3%B3nomas-media-diaria)

- [Media diaria de fallecidos por 100.000 habitantes](https://lab.montera34.com/covid19-r/reports/tablas-escovid19data.html#por-comunidades-aut%C3%B3nomas-media-diaria-por-100.000-habitantes)

2. Mediante **tablas por provincias** de: 

- [Fallecidos por día](https://lab.montera34.com/covid19-r/reports/tablas-escovid19data.html#por-provincia)

- [Media de fallecidos en los últimos 7 días](https://lab.montera34.com/covid19-r/reports/tablas-escovid19data.html#por-provincia-media-diaria)

- [Media diaria de fallecidos por 100.000 habitantes](https://lab.montera34.com/covid19-r/reports/tablas-escovid19data.html#por-provincia-por-100.000-habitantes)

3. Mediante [**gráficos interactivos de fallecidos** por CCAA y provincia](https://lab.montera34.com/covid19-r/dashboard/#fallecidos), tanto de forma lineal como logarítmica. 

4. Mediante **gráficos estáticos de fallecidos por día** (en los últimos 50 días), como en el [ejemplo de Castilla y León](https://lab.montera34.com/covid19/castillaleon.html#varios)

5. Mediante rejillas de comparación de fallecimientos de comunidades y provincias, ya sean:
- fallecimientos por día](url)
- [fallecimientos acumulados por provincia](https://lab.montera34.com/covid19/provincias.html#fallecimientos-provincia)

6. Mediante **[mapas** históricos **animados** con el **número de fallecidos por millón de habitantes**, por provincia](https://lab.montera34.com/covid19/provincias.html#map) 

7. O mediante las trayectorias o relaciones entre:

- el [número de casos y el número de fallecidos](https://lab.montera34.com/covid19/provincias.html#experimentos-provincia)
- [el número de fallecidos en la última semana y el total de fallecidos](https://lab.montera34.com/covid19/provincias.html#experimentos-provincia).



<a name="4"></a>
# 4. La pregunta del millón: ¿son fiables los datos sobre fallecidos de escovid19data?

Escovid19data toma los datos que publican cada día, las CCAA en sus diversas fuentes (*). Puedes acceder a las mismas (que han ido variando a lo largo de la pandemia) en el [fichero diario de datos](https://raw.githubusercontent.com/montera34/escovid19data/master/data/output/covid19-provincias-spain_consolidated.csv) que escovid19data compila (al final de los datos de cada día). 

Las preguntas que están en el aire son:

1. ¿Esos datos pueden variar en el futuro? Es decir, ¿es posible que las CCAA reporten 
posteriormente un número mayor de datos de los que indican a un día concreto?

2. ¿Cómo se comparan esos datos con los que ofrece Sanidad?

Esta pregunta es complicada de responder: muchas de las CCAA no ofrecen un histórico de sus fallecidos, sino solo los datos diarios.

## Variación de los datos de fallecidos en las CCAA

Había una pregunta pendiente:  ¿es posible que las CCAA reporten 
posteriormente un número mayor de datos de los que indican a un día concreto?

Esta pregunta es complicada de responder: muchas de las CCAA no ofrecen un histórico de sus fallecidos, sino solo los datos diarios.

(Pendiente: revisar qué CCAA sí incluye ese histórico, y cuáles no).


<a name="5"></a>
# 5. Comparación de los datos de _escovid19data_ con los de _Sanidad_

Hemos comparado tanto los distintos datos de los PDF de Sanidad (que han sido obtenidos mediante scraping por @mharias) como los datos del CSV histórico de Sanidad (a 28/11/2020).

Eso suponía resolver varias preguntas:

1. ¿Ese CSV está realmente actualizado respecto al PDF?

2. Si lo está, ¿cómo son los datos de escovid19data? ¿Más actualizados? ¿Igual? ¿Menos?

## ¿Qué datos de Sanidad están más actualizados?

Analizando los datos hasta el 26 de noviembre de 2020, según @mharias y @numeroteca , los datos del **fichero histórico del CSV están más actualizados**.

Ello puede comprobarse porque la diferencia, en el acumulado de casos, que es muy similar en muchas comunidades, es positiva en la mayoría de las que han tenido diferencias, es decir, se han añadido casos en el CSV de algunas comunidades.

![Sanidad_fallecidos-CSV_vs_PDF-2020-11-28_20-03-05](https://user-images.githubusercontent.com/65197444/100553476-581d6b80-328e-11eb-911e-f08fbab4beba.jpg)

_Fuente: [@mharias](https://twitter.com/walyt)_


## escovid19data y el fichero histórico CSV de Sanidad: vidas casi paralelas

A continuación, hemos comparado los datos de fallecidos acumulados de escovid19data con los datos de fallecidos acumulados del CSV histórico de Sanidad. 

Hemos hecho la comparación porque, como se ha descrito, los datos del CSV son, a medio plazo, más fiables. Y éste es el resultado:

![escovid19data-vs-csv-sanidad-fallecidos-26-11-2020](https://user-images.githubusercontent.com/65197444/100554290-04ae1c00-3294-11eb-90da-4f5fc4bcad29.jpg)

_Fuente: [@mharias](https://twitter.com/walyt)_

Puede comprobarse que los datos coinciden en buena parte de las CCAA: es decir, que los datos que ofrecen diariamente cada una de ellas coinciden, a medio plazo, con los que ofrece Sanidad.

En otras palabras: en buena parte de las CCAA, los datos de escovid19data son más "reales" (acaban coincidiendo con los del CSV de Sanidad) que los datos que ofrece, a corto plazo, el Ministerio de Sanidad (en su PDF). Una hipótesis es que las CCAA sí reporten el número total de casos, pero no reporten todos los datos de cada uno y, por lo tanto, Sanidad no los dé por buenos hasta que no hayan sido completados.

No obstante, esto no ocurre en todas las CCAA: algunas de ellas sí presentan discrepancias entre los datos de escovid19data y los datos de Sanidad. Se describen a continuación cuáles son y algunas posibles causas. 


<a name="6"></a>
# 6. ¿Por qué hay discrepancias en algunas CCAA (Cataluña, Madrid, País Vasco, Castilla y León)?

Existen dos tipos de discrepancias: mayores (los datos tienen grandes variaciones) y menores (que pueden deberse a algunos ajustes). Han de tenerse en cuenta las escalas de los gráficos.

## La gran diferencia: Cataluña

Cataluña es la gran excepción: el número de fallecidos que reporta esta comunidad (y que recoge escovid19data) es el doble de los datos que se reflejan en Sanidad. Así puede observarse en la gráfica:

![fallecidos-catalunya-26-11-2020](https://user-images.githubusercontent.com/65197444/100554923-9c156e00-3298-11eb-9d87-a0b510e304c2.jpg)

_Fuente: @mharias_


Ello tiene una razón: Cataluña llama a los fallecidos "[defunción](https://dadescovid.cat/documentacio?lang=cas)", y las entiende como:

> las defunciones relacionadas con la COVID-19: que el motivo en el certificado de defunción especifique que la persona ha muerto a causa de la COVID-19 **tenga o no una PCR/TA+**.

Es decir, que incluye a personas que no han sido diagnosticadas expresamente con Covid-19, pero que, en su acta de defunción, han sido catalogadas como tal.

![defunciones-covid-cat](https://user-images.githubusercontent.com/65197444/100555446-d16f8b00-329b-11eb-8250-d19f4e1542e3.jpg)
Fuente: [Dades Covid, Generalitat de Catalunya](https://dadescovid.cat/?lang=cas)

Para ello, toma en cuenta el antes mencionado [criterio de la OMS](https://www.newtral.es/factcheck-pedro-sanchez-fallecidos-coronavirus-oms-echo/20200714/). 

No obstante, si se observa el gráfico de Cataluña, las dos gráficas (en azul, escovid19data, es decir, datos de Salut (la consejería encargada del tema en Cataluña); y en rosa, Sanidad) son prácticamente paralelas. El salto se produce entre finales de abril y finales de mayo, cuando se duplican los datos de Salut, para luego seguir una evolución muy similar.

Más sorprendente es que, contando los fallecimientos según el propio criterio de Sanidad, es decir, comparando los datos publicados en el PDF (actualización diaria) con los datos obtenidos en el CSV (que refleja el histórico), ha habido una discrepancia continua de casos entre ambos hasta muy recientemente: entre 1000 y 1500 casos no completamente actualizados hasta fechas muy recientes.

![catalunya-sanidad-26-11-2020](https://user-images.githubusercontent.com/65197444/100555319-e992da80-329a-11eb-99b3-39eb8a3b73d5.jpg)

## La incógnita: Madrid

Por su parte, Madrid opta en sus propios datos por ofrece distintas cifras sobre fallecimientos, como se observa aquí:

![madrid-fallecidos-29-11-2020](https://user-images.githubusercontent.com/65197444/100555597-c8cb8480-329c-11eb-8fb2-f1ea3306e9b7.jpg)
Fuente: [Salud Madrid](https://www.comunidad.madrid/sites/default/files/doc/sanidad/201129_cam_covid19.pdf), 29/11/2020

Por un lado, ofrece los datos de fallecidos en hospitales ("Fallecidos Hospitales, a la izquierda"), se supone, con confirmación de diagnóstico con Covid-19, es decir, como pide Sanidad. 

Pero a continuación, ofrece los datos de fallecidos marcados así en su certificado de defunción. Se observa que el número de fallecidos de este tipo aumentaría en torno a un 50% el número de fallecidos.

El dato de Sanidad es más próximos al de "Fallecidos Hospitales", como se observa en el gráfico. No obstante, ha de observarse la escala: la diferencia actual está en torno a los _200 fallecidos_, que todavía no han sido incorporados a SiViEs. 
_No queda claro si los fallecidos en otras ubicaciones han sido o no incorporados a SiViEs, por ejemplo, porque no tengan una confirmación de Covid._

## Castilla y León: una discrepancia paralela

En el caso de Castilla y León, hay una trayectoria inversa a la de Cataluña, y única en toda España:

- Los datos de Sanidad son mayores que los de esCovid19data
- Pero ambas trayectorias de fallecimientos acumulados son paralelas: se bifurcan a finales de abril (¿coincidiendo con algún cambio de criterio?) y a partir de ahí, se comportan de la misma manera.


## El caso del País Vasco

El País Vasco esconde un caso particular: a nivel de CCAA, sus propios datos sobre fallecimientos coinciden más o menos, tarde o temprano, con los que ofrece Sanidad.

Sin embargo, el desglose de datos por provincias (que sí se ofrece en todas las demás comunidades) no se publica ([se explica en detalle en este post](http://numeroteca.org/2020/11/11/muerte-por-datos/)). 
Se publica:
* Serie de fallecidos acumulados para todo Euskadi. Acumulados diarios del 24/02/2020 al 15/07/2020. Luego los datos pasan a publicarse semanalmente ¿por qué?
* Serie de fallecidos diarios para todo Euskadi: “Casos positivos fallecidos en Euskadi por fecha de fallecimiento”. Datos diarios desde el 01/03/2020.
* Serie de fallecidos diarios por hospitales en Euskadi. Datos diarios desde el 01/03/2020 desagregados por hospitales.
* Acumulados de fallecidos en cada municipio de Euskadi. No se ofrece la serie de datos temporales, se da el dato de la última fecha disponible con periodicidad semanal. @numeroteca, que es madrina de esta CCAA, analiza [en este post se explica cómo se ha calculado la serie por provincias a partir de estos datos](http://numeroteca.org/2020/11/25/fallecidos-euskadi-provinicias-datos/). 

<a name="7"></a>
# 7. (En el futuro) Las extrapolaciones con otras fuentes nacionales de fallecidos

Queda pendiente (para un análisis futuro) una revisión de estos datos con dos extrapolaciones a nivel autonómico... hechas por fuentes nacionales:

- **ISCIII**: _MoMo: análisis de las muertes estimadas vs. muertes ocurridas en España, comparando con datos de años anteriores, **por CCAA**_:
[https://momo.isciii.es/public/momo/dashboard/momo_dashboard.html#datos](https://momo.isciii.es/public/momo/dashboard/momo_dashboard.html#datos
)

- **INE**. _Defunciones semanales, acumuladas y variación interanual del acumulado. Total nacional y **provincias**. 2020-2020_

Y ver qué podemos comparar de los datos que tenemos (por CCAA y por provincias) respecto a los fallecimientos que hay...