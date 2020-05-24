**obj 8a***

El modelo relacional es el paso en el que se pasa del modelo E-T a tablas y relaciones.



## Elementos

### Relación o Tabla

Es una tabla con compuesta por filas y columnas.
Las relaciones deben cumplir una serie de propiedades.

- Cada relación en la base de datos tiene un nombre único.

- Cada celda en una tabla tiene un valor atómico.

- No es necesario definir un orden en las tuplas.

- No debe haber tuplas duplicadas.

- No debe haber atributos con el mismo nombre en la misma relación.

  

### Atributo

 Es una columna en una tabla o relación.



### Dominio

 Es un conjunto de los posibles valores que pueden tomar los atributos en una tabla.



### Tupla o Registro

 Es una fila en una tabla.



### Grado

Es el número de atributos o columnas en una tabla.



### Tipos de relaciones

Cuando se hace el mapeo de las relaciones desde el modelo conceptual al modelo relacional, las cardinalidades se transforman en diferentes tipos de relaciones.

**Relación 1-1**: En este relación la llave primaria de la tabla A se convertirá en llave foránea en la tabla B y la llave primaria de la tabla B se convertirá en llave foránea en la tabla A. 

**Relación 1-N**: En este relación  la llave primaria de la tabla A se convertirá en llave foránea en la tabla B.

**Relación 1-N con identificación**: En esta relación la llave primaria de primaria de la tabla A se convierte en la llave primaria de la tabla B.

**Relación N-M**: Esta relación se convierte en una nueva tabla, en la que la llave primaria estará compuesta por las llaves primarias de las tablas A y B.



### Llave candidata o identificador

Es un atributo que podría identificar una tupla de manera única en una relación o tabla.



### Llave primaria

Es un atributo elegida del conjunto de atributos de llaves candidatas que identifica a una tupla de manera inequívoca en una relación.



### Llave foránea

Es un atributo o un conjunto de atributos que son la llave primaria en otra relación.



***obj 10***, ***obj 7***

## SQL



SQL o Structured Query Language (Lenguaje de Consulta Estructurado) es un lenguaje estándar de bases de datos relacionales que soporta y hace uso del 

-  Lenguaje de Definición de Datos (DDL) para estructurar una base de datos y controlar el acceso a los datos guardados en ella.

- Lenguaje de manipulación de datos (DML) para recuperar y actualizar datos. 

SQL es un lenguaje declarativo en el que se especifica lo que se quiere hacer (crear, consultar) en lugar de cómo hacerlo.

## Definiendo una Base de Datos en SQL

### Estándares de nombrado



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

La sintaxis para crear una tabla puede ser:

~~~ ddl
CREATE TABLE TableName (
   atributeName dataType,
   ...
);
~~~

Para alterar o modificar una tabla, por ejemplo, para agregar una columna, se usa:

~~~ddl
 ALTER TABLE NombreTable ADD nuevaColumna dataType(#caracter);
~~~

Para renombrar una tabla se usa:

~~~ddl
RENAME TABLE nombreTablaAnterior TO nombreTablaNuevo;
~~~

Finalmente para eliminar una tabla se usa:

~~~ddl
DROP TABLE nombreTabla;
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



### Otros comandos importantes

##### SELECT

Este operador se usa para recuperar datos de una base de datos.

Se forma general es:

~~~ddl
SELECT nombreColumna1, nombreColumna2, ...
FROM nombreTabla 
WHERE predicado
...
;
~~~

En el caso de que se quiera recuperar todas las columnas de una tabla se usa:

~~~ddl
SELECT *
FROM nombreTabla 
...
;
~~~



##### UPDATE

Este operador se usa para actualizar valores  ya almacenados en una talbla.

Su forma es:

~~~ddl
UPDATE nombreTabla
SET nombreColumna = nuevoValor
...
WHERE predicado;
~~~



***obj 10c***

##### INSERT

Este operador se usa para insertar o añadir nuevos registros en una tabla. 

Su forma es:

~~~ddl
INSERT INTO NombreTabla [(nombreAtributo [,nombreAtributo]. . .)] 
VALUES (valor[,valor] . . .);
~~~

Para nuestro ejemplo sería:

~~~ddl
INSERT INTO  Cliente (cli_id, cli_nombre, cli_telefono, cli_email, cli_MaxArriendo, cli_preferencia) 
VALUES (‘c001’, “Tomás García”, 3114357689, “tgarcia@gmail.com”, 1.240.000, ‘VIP’);
~~~



#####  DELETE

Este operador se usa para eliminar registros de una tabla con elementos ya almacenados.

Su forma general es:

~~~ddl
DELETE
FROM nombreTabla
WHERE predicado;
~~~



***obj 9***

### Restricciones de integridad

Para garantizar la normalización correcta en una base de datos es necesario que sus elementos cumplan con una serie de restricciones, conocidas como restricciones de integridad.



#### Restricciones de campo

Esta se da cuando se especifica en un campo o columna de una tabla que no puede estar vacío.

Su forma es:

~~~
...
nombreAtributo tipoDato NOT NULL,
...
~~~



#### Restricciones de dominio

Están asociadas a los dominios, y delimita los posibles valores que pueden tomar los atributos de una relación.

Su forma es:

~~~
CREATE DOMAIN NombreDominio AS tipoDato
DEFAULD opcionPorDefecto
CHECK (CondicionBusqueda);
~~~



#### Restricciones de Entidad

Son aplicables a las relaciones bases, es decir, a las relaciones que corresponden a una entidad en el modelo conceptual y cuyas tuplas se guardan físicamente en la base de datos.

Esta restricción dice que la llave primaria de una base relación no puede ser nula o vacía.

Por ejemplo, `emp_id` que es la llave primaria de la relación `Empleado`, no podría ser nula.



~~~ddl
...
llavePrimaria tipoDato NOT NULL,
...
PRIMARY KEY (llavePrimaria),
~~~



#### Integridad referencial

Esta restricción dice que si existe una llave foránea, esta debe referenciar a una llave primaria o llave candidata que permita identificar de manera única una tupla en una relación. Si no es así, la llave foránea debe ser nula. 

Por ejemplo, tenemos la relación `Sucursal`en la que trabaja un empleado con llave primaria `emp_id`, luego esta llave sería la llave foránea que permite referenciar al empleado en la relación `Sucursal`.

Su notación es:

~~~ddl
FOREIGN KEY (llaveForanea) REFERENCES TablaReferencia,
~~~

En SQL, cuando se realizan cambios en una tabla cuya llave primaria es llave foránea en otra tabla, es posible que se transfieran a esas tablas que se están referenciando. las acciones pueden ser:



**CASCADE**

Elimina el registro en la tabla primaria y  consecutivamente los registros en las demás tablas en las que se está referenciando. 

~~~ddl
FOREIGN KEY (llaveForanea) REFERENCES TablaReferencia ON CASCADE,
~~~



**SET NULL**

Elimina el registro de la tabla primaria y modifica los demás registro en las tablas secundarias  a nulo o vacío.

~~~ddl
FOREIGN KEY (llaveForanea) REFERENCES TablaReferencia ON SET NULL,
~~~



**SET DEFAULD**

Elimina el registro de la tabla primaria y modifica los demás registro en las tablas secundarias a una valor predeterminado.

~~~ddl
FOREIGN KEY (llaveForanea) REFERENCES TablaReferencia ON SET DEFAULD,
~~~



**NO ACTION**

No realiza la modificación.

~~~ddl
FOREIGN KEY (llaveForanea) REFERENCES TablaReferencia ON NO ACTION,
~~~



#### Restricciones generales

Están asociadas a las requisitos o normas que debe cumplir la base de datos, los duales son establecidos por el administrador o por los usuarios de la misma.


La sintaxis es como sigue:

~~~ ddl

CREATE ASSERTION NombreAfirmacion
CHECK(condicionBusqueda),
...
~~~

