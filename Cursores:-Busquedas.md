Reaizar la siguientebusqueda con cursores: 

Buscar todos los registros y mostrar el nombre, la edad y el useldo base de todos los datos.

Nombre + Edad + Sueldo Base

`DECLARE
               CURSOR CUR_1 IS SELECT * FROM TRABAJADOR;
               CURSOR CUR_2 IS SELECT * FROM NOMINA;
               BEGIN
               FOR REC IN CUR_1 LOOP  --REC= REGISTRO, SE PUEDE PONES CUALQUIER NOMBRE
               FOR REC2 IN CUR_2 LOOP
               IF REC.SEGURO = REC2.SEGURO THEN
               DBMS_OUTPUT.PUT_LINE('NOMBRE: ' || REC.NOMBRE || '  EDAD: ' || REC.EDAD || ' SUELDO_BASE: ' || REC2.SUELDO_BASE );
               END IF;
               NULL;
               END LOOP;
               END LOOP;
               END;
               /
               SET SERVEROUTPUT ON;`

Generar un procedimiento almacenado que efectue un update masivo, que actualice las horas laboradas a 40 para todos los trabajadores, y debe imprimir la invocacion del procedimiento.

Nombre: Ana Sueldo: 6000 Horas: 40 Pago: 24000

UPDATE  NOMINAS SET HORAS_LABORADAS = NULL WHERE SEGURO = 1