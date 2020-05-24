Durante el proceso de diseño de bases de datos, se tienen cuenta todos sus elementos. en particular en el nombrado de las partes de la base de datos.

A continuación se mostrará un ejemplo con todos los estándares de nombrado requeridos: 

~~~
CREATE TABLE Empleado
  (
    idEmpleado Numerico(13),
    nombre String(27),
    direccion VARCHAR(20), 
	cargo String(27),
	salario Monetario(100-100000),
    PRIMARY KEY (idEmpleado)
  );
~~~

