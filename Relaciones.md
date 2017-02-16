Existen en el paradigma relacional las siguientes relaciones:

* Uno a Uno.
* Uno a Muchos.
* Muchos a Uno.
* Muchos a Muchos.

Todas ellas tienen las siguientes propiedades:

1. Direccionalidad. (Dependencia)
2. Cardinaliad. (Numero de)
3. Ordinaridad. (Orden de creacion)

_____________           _____________
|_TRABAJADOR_|         |____NOMINA___|FK
|            | <-----  |             |
|            |PK       |             | 
|____________| ||----->|_____________|
 

Generar un procedimiento almacenado que permita ingresar las horas que  trabajo  X trabajador.
¿Que estructura debe tener el procedimiento?
UPDATE()
Usar DENTRO del procedimiento un UPDATE.

Update nomina set hora_laborada = 40 where  seguro = 1;
Update nomina set hora_laborada = 30 where  seguro = 2;
Update nomina set hora_laborada = 42 where  seguro = 3;
Update nomina set hora_laborada = 48 where  seguro = 4;
  