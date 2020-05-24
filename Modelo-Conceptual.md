# Elementos

**Entidades**

Son los primordiales objetos de datos acerca de la información que se debe reunir. Suelen aludir a una persona, lugar, cosa o evento de tendencia. Su forma de representación en un modelo ER es un rectángulo como el que se verá a continuación: 

<img src="C:\Users\mateo\OneDrive\Imágenes\wiki-modelado.wiki\captures\entidad.JPG" style="zoom:100%;" />

​                                                                          			

**Atributos**

Son particularidades de las entidades que proporcionan detalles representativos sobre ellos, la instancia particular de este se denomina como valor de atributo, existen dos tipos de atributos que son los identificadores y descriptores. El identificador se emplea para decretar de una manera exclusiva la instancia de una entidad, se caracterizan porque se escriben subrayados. En cuanto a los descriptivos se utilizan para especificar una particularidad no única de una instancia particular. Se utiliza una elipse para representar a los atributos, como se muestra a continuación: 

​                                     <img src="C:\Users\mateo\OneDrive\Imágenes\wiki-modelado.wiki\captures\atributo.JPG" style="zoom:10%;" />                                      <img src="C:\Users\mateo\OneDrive\Imágenes\wiki-modelado.wiki\captures\llave.JPG" style="zoom:10%;" />

​								Atributo identificador                          Atributo descriptor	

**Relaciones**

Las relaciones simbolizan asociaciones que existen en el mundo real  entre una o varias entidades. Estas relaciones se denominan en términos de grado, conectividad y existencia. El significado que está más relacionado con el término relación es adecuado por la conectividad entre las ocurrencias de la entidad, ésta se representa por medio de un diamante, como se muestra a continuación:

<img src="C:\Users\mateo\OneDrive\Imágenes\wiki-modelado.wiki\captures\relacion.JPG" style="zoom:10%;" />

**Rol**

Es el nombre con el cual se denomina el extremo de una relación, colocar estos nombres es muy importante para evitar ambigüedades, estos nombres en la mayoría de los casos suelen ser sustantivos y se usan para agremiar las conectividades adecuadas con los dos roles diferentes de la entidad individual.

![](C:\Users\mateo\OneDrive\Imágenes\wiki-modelado.wiki\captures\Rol.JPG)

**Participación de una entidad en la relación**

La existencia de esta no siempre es obligatoria, cuando la existencia es opcional esta se define con 0 que se coloca en la línea de conexión que hay entre una relación y una entidad, en cuanto a la existencia obligatoria se denota una conectividad de 1 como mínimo.



**Cardinalidad de una entidad en la relación**

Se denomina cardinalidad a la cantidad de elementos asociados con la conectividad, son tres relaciones binarias para la construcción fundamental de una conectividad que son, uno a uno, uno a muchos y muchos a muchos, el número uno se utiliza para decir que es solo un elemento, y ‘N’ para denominar muchos elementos.

​                                                   ![](C:\Users\mateo\OneDrive\Imágenes\wiki-modelado.wiki\captures\cardinalidad.JPG)

  **Proceso para hacer un modelo conceptual**



Se iniciará reconociendo cuales son las entidades con sus respectivos atributos, después de esto se crea una tabla en la cual en la primer columna va el nombre del atributo, y el segunda columna su valor.

​			**Sucursal**

| Atributo          | Valor     |
| ----------------- | --------- |
| idSucursal        | Numérico  |
| dirección         | String    |
| ciudad            | Varchar   |
| códigoPostal      | Numérico  |
| télefono1         | Numérico  |
| télefono2         | Numérico  |
| télefono3         | Numérico  |
| fechaPosesionJefe | Fecha     |
| nombreJefe        | String    |
| bonoJefe          | Monetario |



​		**Empleado**

| Atributo   | Valor     |
| ---------- | --------- |
| idEmpleado | Numérico  |
| nombre     | String    |
| dirección  | Varchar   |
| cargo      | String    |
| salario    | Monetario |

​		**Cliente**

| Atributo        | Valor     |
| --------------- | --------- |
| idCliente       | Numérico  |
| nombre          | String    |
| télefono        | Numérico  |
| email           | String    |
| máxArriendo     | Monetario |
| preferencia     | String    |
| tipoPreferencia | Char      |

​		**Contrato alquiler**

| Atributo             | Valor     |
| -------------------- | --------- |
| idCliente            | Numérico  |
| métodoPago           | Char      |
| pagoDeposito         | Monetario |
| duración             | Numérico  |
| fechaInicio          | Fecha     |
| fechaFin             | Fecha     |
| códigoDepositoPagado | String    |
| totalDeposito        | Monetario |

​		**Propiedad**

| Atributo     | Valor     |
| ------------ | --------- |
| idPropiedad  | Numérico  |
| dirección    | Varchar   |
| ciudad       | String    |
| códigoPostal | Numérico  |
| tipo         | char      |
| área         | Numérico  |
| alquiler     | Monetario |
| datosDueño   | String    |

​		**Periódico**

| Atributo        | Valor    |
| --------------- | -------- |
| idPeriódico     | Numérico |
| nombre          | String   |
| dirección       | Varchar  |
| teléfono        | Numérico |
| personaContacto | String   |

​		**Clasificado**

| Atributo      | Valor     |
| ------------- | --------- |
| idClasificado | Numérico  |
| resúmen       | String    |
| costo         | Monetario |



​      Al final este proceso, se procede a hacer una tabla entre las entidades para así determinar las relaciones que hay entre ellas.

|                   | Sucursal                                                     | Empleado                                                     | Cliente                                                      | Contrato alquiler                                            | Propiedad                                                    | Periódico                                                | Clasificado                           |
| ----------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | -------------------------------------------------------- | ------------------------------------- |
| Sucursal          |                                                              | Una sucursal tiene muchos empleados                          | Una sucursal tiene muchos clientes registrados. El registro lo hace un empleado. Dato: fecha de registro |                                                              |                                                              |                                                          |                                       |
| Empleado          | Un empleado es jefe en una sucursal Datos: fecha de inicio y bonificación | Un empleado **puede** ser supervisor de muchos empleados     | Un empleado **registra** un cliente en una sucursal. Dato: fecha de registro |                                                              | Un empleado administra hasta 100 propiedades                 |                                                          |                                       |
| Cliente           | Un cliente está registrado en una sucursal. Dato: fecha de   | Un cliente es registrado en una sucursal por un empleado. Dato: fecha de registro | Un cliente puede hacer varios contratos de arrendamiento     | Un cliente puede hacer varios contratos de arrendamiento     |                                                              |                                                          |                                       |
| Contrato alquiler |                                                              |                                                              | Un contrato de alquiler tiene un cliente                     |                                                              | Un contrato de alquiler tiene una propiedad a alquilar       |                                                          |                                       |
| Propiedad         |                                                              | Una propiedad es administrada por un empleado                |                                                              | Una propiedad puede ser arrendada varias veces, por tanto tiene muchos contratos |                                                              | Es ofrecida en uno o más periódicos Datos: resumen/costo | Es ofrecida en uno o más clasificados |
| Periódico         |                                                              |                                                              |                                                              |                                                              | Publica un clasificados sobre las propiedades. Datos: resumen/costo |                                                          | Pública uno o más clasificados        |
| Clasificado       |                                                              |                                                              |                                                              |                                                              | Anuncia una propiedad                                        |                                                          | Es publicada en un periódico          |



​	

  

