# **Práctica obligatoria evaluable: Procesamiento de documentos científicos**

## Descripción
Se quiere disponer de un programa en Ruby que sea capaz de procesar una colección de
documentos científicos con el fin de conocer diferente información relacionada con ellos. Hay dos tipos de documentos: documentos científicos y descripciones de enfermedades obtenidas de Wikipedia. Un ejemplo
de documento con información obtenida de Wikipedia.

El formato de cada descripción de enfermedad de la Wikipedia es la siguiente:
- En la primera línea aparece un identificador de documento.
- En la segunda línea aparece el año de la última actualización del documento.
- En la tercera línea aparece el título del documento, que en este caso coincide con el nombre de la enfermedad rara que se describe.
- A partir de ahí cada nueva sección del artículo (ya sea el resumen, introducción, conclusiones, etc.) se encuentra separada del resto por los símbolos “- -“ y “- -“.

El formato de cada documento científico es el siguiente:
- En la primera línea aparece el nombre de la revista en la que se ha publicado el
artículo.
- En la segunda línea aparece un identificador del artículo.
- En la tercera línea aparece el año de publicación del artículo.
- La siguiente línea entre los primeros símbolos “- -“ y “- -“ se corresponde con el título del artículo.
- A partir de ahí cada nueva sección del artículo (ya sea el resumen, introducción, conclusiones, etc.) se encuentra separada del resto por los símbolos “- -“ y “- -“.
Los diferentes artículos que se proporcionan se corresponden con artículos científicos escritos
en inglés y relacionados con investigación sobre Enfermedades Raras. En todos los artículos
aparece el nombre de una enfermedad rara acompañada de su acrónimo al menos una vez.

Se proporciona una colección de 23 artículos. Se deberán procesar todos ellos, almacenando y
estructurando la información de forma adecuada para poder consultar cierta información. Se
pide lo siguiente:

1. Mostrar los títulos de los artículos ordenados alfabéticamente y publicados en un año dado.
2. Mostrar el listado de revistas en las que se han publicado los artículos de toda la colección.
3. Dado un acrónimo, buscarlo en los diferentes artículos y mostrar los títulos de aquellos que
contengan el acrónimo.
4. Dado el nombre de una revista y un acrónimo, mostrar los títulos de los artículos publicados
en dicha revista que contengan el acrónimo.
5. Dado un año de publicación, mostrar para cada artículo publicado en ese año el listado de
acrónimos que contiene acompañados de sus formas expandidas.
6. Dado un identificador de artículo, mostrar un listado de los acrónimos que contiene,
acompañado del número de veces que aparece cada acrónimo en el artículo.
7. Mostrar los títulos e identificador de todos aquellos artículos que no contengan ningún
acrónimo.
8. Dado el nombre de una revista, mostrar toda la información de los artículos publicados en
dicha revista. La información para cada artículo debe mostrarse como sigue:

> _- - - - - - - - - - - - - - -_

> _Title: Texto correspondiente al título (Año publicación)_

> _Abstract: Texto correspondiente al resumen_

> _Section number: Número entero indicando el número de secciones_

> _Sections: (El listado de las diferentes secciones)_

Si se trata de un documento de Wikipedia, se tiene que mostrar así:

> _- - - - - - - - - - - - - - -_

> _Title: Texto correspondiente al título (Año publicación)_

> _Introduction : Texto correspondiente al resumen_

> _Section number : Número entero indicando el número de secciones_

> _Sections:_

> _El listado de las diferentes secciones_

> _- - - - - - - - - - - - - - -_

9 . Tratar de agrupar los artículos que se refieran a la misma enfermedad o a la misma
temática. Dado que una agrupación real es subjetiva y puede variar dependiendo de quién
la haga (diferentes personas leyendo los mismos artículos podrían agruparlos en grupos
distintos), cada alumno establecerá los criterios que le parezcan más convenientes para
agrupar las noticias.
Una posible forma de hacer esto es comparar los acrónimos que contienen los diferentes
artículos, o comparar los acrónimos según estén repartidos a lo largo del artículo, o
comparar los acrónimos y los títulos, o comparar solo los títulos, o las palabras que se
consideren más representativas de cada documento, etc. Es un apartado libre donde cada
uno debe decidir qué algoritmo diseña para realizarlo.
Los diferentes grupos resultantes se deben mostrar así:

> _Cluster 1_

> _4453495 - The expanding syndrome of amyotrophic lateral sclerosis:_

> _a clinical and molecular odyssey_

> _4443026 - Miro1 deficiency in amyotrophic lateral sclerosis_

> _Cluster..._


10 . Calcular ciertas estadísticas relacionadas con los grupos de documentos similares: número
de grupos; número medio de documentos por grupo: número medio de artículos científicos
y número medio de documentos de Wikipedia por grupo; número de grupos con todos los
documentos de la misma fecha y número de grupos con documentos de fechas variadas y
número de grupos con solo un documento.

## Ejemplos de acrónimos y sus formas expandidas:
1. HSF <-> Heat shock transcription factor
2. TTF-1 <-> Thyroid transcription factor 1 (o bien habrían servido también los siguientes caracteres: Thyroid transcription factor 1)
3. MTHFR <-> methylenetetra-hydrofolate reductase (o bien habrían servido también los siguientes caracteres: methylenetetra-hydrofolate reductase)
4. ALS <-> amyotrophic lateral sclerosis
5. USH <-> Usher syndrome

