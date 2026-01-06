> [!NOTE]
> La siguiente guía está adaptada e informada con intenciones entendibles para mentores y/o equipo de apoyo del taller. No está pensada ni adaptada para un público general, por lo que pueden surgir términos incoherentes, ambigüedades o abreviaturas.

> [!WARNING]
> Esta guía es compatible con Zapemi Shield V1 (Placa blanca) y V2 (Placa Verde). Ambas placas son de igual funcionamiento, solo corrigen errores de posicionamiento en el físico.

## Librería para Zapemi Shield

Esta librería sirve para simplificar los procesos de código, y conexiones en si misma. Sus usos son para testeo, educación, entre otros. Lo primero es verificar que todas las conexiones estén correctamente realizadas, y **SIEMPRE** verificar que positivo (+) y negativo (-) estén correctamente ubicados **ANTES DE ENCENDER EL ROBOT**.

A continuación, se especifican los pines a utilizar en caso de escribir en Arduino Nativo. Los que tienen marcada una X `[X]`, es porque es muy probable que no funcionen adecuadamente debido a adaptaciones de la placa, o porque se utilizaron piezas con defectos para completar el robot.

**SERVOMOTORES:**
```
SERVO NO (IZQUIERDA Y DERECHA): Digital 7
SERVO SI (ARRIBA Y ABAJO): Digital 8 [X]
SERVO GOLPE (GARRA): Digital 9 [SOLO FUNCIONA SI EL ROBOT TIENE UNA GARRA]
```

**SEGUIDOR:**
```
IZQUIERDO (0 A 1): Digital 10
IZQUIERDO (0 A 1023): Analógico 2

CENTRO (0 A 1): Digital 4
CENTRO (0 A 1023): Analógico 1

DERECHO (0 A 1): Digital 2
DERECHO (0 A 1023): Analógico 0
```

**ULTRASONIDO:**
```
ECHO: Digital 12
TRIGGER: Digital 13
```

**PUENTE H (TRABAJANDO CON L9110s):**
```
A1A: 11
A1B: 3
B1A: 5
B1B: 6
```

**BLUETOOTH (POR SERIAL DIRECTO):**
```
RX - TXD: Digital 0 (RX Originalmente)
TX - RXD: Digital 1 (TX Originalmente)
```

**PANTALLA 0.98" I2c**
```
SCL: A5
SDA: A4
```

En la siguiente página comenzarán a ver el funcionamiento de la librería.