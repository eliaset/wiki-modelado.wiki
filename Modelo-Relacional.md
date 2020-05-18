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





## Restricciones de integridad

Para garantizar la normalización correcta en una base de datos es necesario que sus elementos cumplan con una serie de restricciones, conocidas como restricciones de integridad.



#### Restricciones de dominio

Están asociadas a los dominios, y delimita los posibles valores que pueden tomar los atributos de una relación.



#### Restricciones de Entidad
Son aplicables a las relaciones bases, es decir, a las relaciones que corresponden a una entidad en el modelo conceptual y cuyas tuplas se guardan físicamente en la base de datos.

Esta restricción dice que la llave primaria de una base relación no puede ser nula o vacía.

Por ejemplo, `emp_id` que es la llave primaria de la relación `Empleado`, no podría ser nula.



#### Integridad referencial

Esta restricción dice que si existe una llave foránea, esta debe referenciar a una llave primaria o llave candidata que permita identificar de manera única una tupla en una relación. Si no es así, la llave foránea debe ser nula. 

Por ejemplo, tenemos la relación `Sucursal`en la que trabaja un empleado con llave primaria `emp_id`, luego esta llave sería la llave foránea que permite referenciar al empleado en la relación `Sucursal`.



#### Restricciones de dominio

Están asociadas a los dominios, y delimita los posibles valores que pueden tomar los atributos de una relación.



