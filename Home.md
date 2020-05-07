# Especificaciones y aclaraciones sobre la base de datos por provincias Escovid19data

## Hospitalizados

La variable `hospitalized` mezcla valores acumulados y diarios. Esto es así porque la fuente de las comunidades autónomas uniproviniciales, y alguna otra comunidad, es la del [ISCIII](https://covid19.isciii.es/) que mezcla ambos valores. En el caso de Madrid y Galicia, por ejemplo ha pasado de ser datos acumulados, a ser datos del día, a volver a ser datos acumulados.

## Andalucía

2020.05.07. Informa @congosto: En la web de estadística de la Junta de Andalucía (https://www.juntadeandalucia.es/institutodeestadisticaycartografia/badea/informe/anual?CodOper=b3_2314&idNode=42348) se ha cambiado el formato. Hay tres cambios: 

1. Los confirmados pasan a ser confirmados PCR. 
1. Se añade una columna de confirmados totales y confirmados < 14 días. 
1. Por eso han interrumpido la serie temporal y han escondido el enlace.

## Extremadura

**¿Qué pasa con Extremadura entre el 27 y el 28 de abril?** Hay un salto en los confirmados que indica que algo falla. La razón es que la Junta de Estremadura estuvo dando cifras de casos confirmados por PCR y test hasta que hace unos días decidió publicar sólo PCR. En la base de datos del ISCIII están las dos cifras, pero como no viene por provincias no hemos podido ajustar la serie.





