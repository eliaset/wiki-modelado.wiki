## Estándares de nombrado



Durante el proceso de diseño de bases de datos, se tienen cuenta todos sus elementos. en particular en el nombrado de las partes de la base de datos.



#### Dominios

Los dominios de la base de datos permiten limitar el rango de valores que se le pueden asignar a los atributos de una entidad.

La sintaxis es la siguiente:

~~~DDL
CREATE DOMAIN DomainName AS dataType
  DEFAULD defauldOption
  CHECK (searchCondition);
~~~



#### Tablas y/o Relaciones

Las tablas representan un conjunto de columnas y filas en el que se almacenan una serie de datos. Puede ser una entidad o/y una relación.

La sintaxis para nombrar las tablas puede ser `CamelCase` o `snake_case` :

~~~ ddl
CREATE TABLE TableName (
   atributeName dataType,
   ...

)
~~~



#### Llaves Primarias

La llave primaria o llave principal permite identificar de manera única un registro en la base de datos.

La sintaxis es como sigue:

~~~ddl
...
PRIMARY KEY (namePrimaryKey),
...
~~~



#### Llaves Foráneas

Las llaves foráneas en una tabla específica hacen referencia a la llave primaria de una tabla previa.

La sintaxis es como sigue:

~~~ddl
 ...
 FOREIGN KEY (nameForeignKey) REFERENCES nameEntityToReference
 ...
~~~



#### Campos 

Un campo es una columna en la tabla de una entidad. Un campo se traduce como un atributo en el modelo conceptual/lógico



#### Restricciones 

Las restricciones limitan o verifican si se cumplen ciertas condiciones.
La sintaxis es como sigue:

La sintaxis es como sigue:

~~~ ddl
...
CHECK(searchCondition),
...
~~~











