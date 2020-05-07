# Especificaciones y aclaraciones sobre la base de datos por provincias Escovid19data

## Hospitalizados

La variable `hospitalized` mezcla valores acumulados y diarios. Esto es así porque la fuente de las comunidades autónomas uniproviniciales, y alguna otra comunidad, es la del [ISCIII](https://covid19.isciii.es/) que mezcla ambos valores. En el caso de Madrid y Galicia, por ejemplo ha pasado de ser datos acumulados, a ser datos del día, a volver a ser datos acumulados.

## Extremadura

**¿Qué pasa con Extremadura entre el 27 y el 28 de abril?** Hay un salto en los confirmados que indica que algo falla. La razón es que la Junta de Estremadura estuvo dando cifras de casos confirmados por PCR y test hasta que hace unos días decidió publicar sólo PCR. En la base de datos del ISCIII están las dos cifras, pero como no viene por provincias no hemos podido ajustar la serie.



