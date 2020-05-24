***obj 8b***, ***obj 11***

### Comparación entre los elementos del modelo conceptual y el modelo relacional



****

| Modelo Conceptual / Lógico | Modelo Relacional |
| -------------------------- | ----------------- |
| Entidad / relación         | Tabla             |
| Atributo                   | Columna / Campo   |
| Registro                   | Fila / Tupla      |
| Atributo principal         | Llave primaria    |
|                            |                   |



### Transformando el modelo conceptual al modelo relacional



Usaremos en el ejemplo que ya habíamos presentado para hacer la transformación del modelo conceptual/lógico al modelo relacional.



Partimos del modelo lógico.



<img src="captures/merCheng.png" alt="Modelo Lógico"  />



Se procede a convertir las entidades con sus atributos a tablas , identificando las llaves primarias de cada una de ellas.

Aquí las llave primaria es `#cli_id `

![Entidad Cliente](captures/eCliente.jpg) ![Entidad ContratoAlquiler](captures/eContratoAlquiler.jpg)



Y así con todas las tablas.

Pasamos a establecer las relaciones entre las tablas; en este caso la relación es de uno a muchos. e indica que un cliente puede firmar varios contratos de alquiler.



![](captures/eContratoAlquiler.jpg)

![](captures/R1_N.jpg)

![](captures/eCliente.jpg)



Realizamos este mismo proceso con todas las entidades.

Para finalmente hacemos la conversión al modelo relacional.



<img src="captures/modeloRelacional.jpg" alt="Modelo Relacional"  />