Un cursor  es cualquier sentencia SELECT(Pero mucho mas eficiente, es un select de alto desempeño), Nos permite "congelar" un select y operar internamente sobre el. Cualquier sentencia SELECT puede ser manipulada mediante un cursor. 


EJEMPLO: 
1.-Generar la siguiente tabla.
 ___________________
|_______DANCE_______|                
|Id_dance Integer   | PK
|Nombre Varchar2(20)|
|Edad     Integer   |
|                   |
|                   |
|___________________|

`Create table Dance(Id_dnace integer, nombre varchar2(20), edad integer, constraint pk_id_dance Primary Key(id_dance));`

2.-Generar los siguientes Registros.

Id  Nombre  Edad
1   Juan    16
2   Pedro   20
3   Luis    45
4   Jose    70

`INSERT INTO Dance VALUES (1,'Juan',16);`
`INSERT INTO Dance VALUES (2,'Pedro',20);`
`INSERT INTO Dance VALUES (3,'Luis',45);`
`INSERT INTO Dance VALUES (4,'Jose',70);`

`Select * from dance;`

3.-Obtener un reporte(SELECT) con lo siguiente:

Imprimir el nombre con la edad del cliente: Si el cliente es menor de 18 años, debe aparecer en una nueva columna "Precoz", y si es mayor de edad "Viejo".

Ejemplo:

Nombre   Edad  Estatus
Juan     16    Precoz
Pedro    20    Viejo

SOLUCION:
CON CURSORES:
 
`SET SERVEROUTPUT ON;
Declare 
estatus varchar2(20);
cursor cur1 IS Select * from Dance;                   -- Declaracion del cursor
BEGIN 
For rec In cur1 Loop                                  --Rec = Registro 
IF rec.edad<18 THEN 
estatus:='Precoz';
dbms_output.put_line('Nombre: '||rec.nombre||'    Edad: '||rec.edad||'    Estatus: '||estatus);     --Imprimir una linea
ELSE
estatus:='Viejo';
dbms_output.put_line('Nombre: '||rec.nombre||'    Edad: '||rec.edad||'    Estatus: '||estatus);
END IF;
END LOOP;
END;
/`


EJEMPLO2:
a)Imprimir el siguiente esquema;

 ___________________          ____________________
|_______DANCE_______|        |_________NOMINA________|               
|Seguro   Integer   |PK      |Id_Nomina Integer      |PK
|Nombre Varchar2(25)|-||----°|Seguro Integer         |FK
|Edad     Integer   |        |Sueldo_Base Float      |
|                   |        |Horas_Laboradas Integer|
|                   |        |Fechas_Pagos Date      |
|___________________|        |_______________________|

b)Imprimir los siguientes datos.

SEGURO    NOMBRE   EDAD   SUELDO_BASE   HORAS_LABORADAS    FECHA_PAGO
  1        Ana      28       6000              40              -
  2       Pedro     40       8000              30              -
  3       Juan      35       7000              42              -
  4       Karla     41       10,000            48              - 

