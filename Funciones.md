La librería a importar es `Zapemi_ShieldV1.h`. Las dependencias necesarias y la librería en sí misma se encuentran en el USB Kingston de Zapemi.

> [!NOTE]
> Considere como código base el siguiente código.

```c++
#include <Zapemi_ShieldV1.h>

void setup() {
  // Código que se ejecuta una sola vez.
}

void loop() {
  // Código que se repite en bucle.
}
```

> [!TIP]
> Los siguientes comandos de inicialización de componentes, idealmente utilizar solo que se va a utilizar, tanto para ahorrar memoria como energía.

```c++
usarMotores(); // Motores y funciones de movimiento
usarCabeza(); // Servomotores de la cabeza
usarGolpe(); // Garra
usarPantalla(); // La pantalla
usarSensores(); // Ultrasonido y siguelineas
```

**Adicionalmente, integré un comando que inicializa el monitor serial.**
En vez de escribir, `Serial.begin(9600);` puedes utilizar `monitor();`

---

> [!TIP]
> Para los siguientes comandos de movimiento, verifique la polaridad correcta de los motores respecto de su puente h.

> [!NOTE]
> La velocidad de los motores va desde 0 a 255, la cual dependerá y variará exclusivamente del nivel de batería y componentes conectados a la placa. Considere la variable "vel" como la velocidad escrita en números del 0 al 255.

**Avanzar con ambos motores a la misma velocidad:**
```c++
  avanzar(vel);
```

**Avanzar con motores a velocidades independientes:**
```c++
  avanzar(velIzq,velDer);
```

**Retroceder con ambos motores a la misma velocidad:**
```c++
  retroceder(vel);
```

**Retroceder con motores a velocidades independientes:**
```c++
  retroceder(velIzq,velDer);
```

**Giro cerrado a la izquierda:**
```c++
  izquierda(vel);
```

**Giro cerrado a la derecha:**
```c++
  derecha(vel);
```

**Detenerse**
```c++
  detener();
```

---

> [!TIP]
> Los siguientes comandos son de sensores. En los sigue líneas fíjate que no estén mezclado analógicos con digitales (Ej: DER: A, IZQ: D, CENT: D), es una o la otra. En el ultrasonido fíjate en el Echo y Trigger para no tener problemas de medición. Generalmente trabajaremos con lógica digital 0 y 1 para los sigue líneas.

**Utilizando seguidor digital (0 a 1):**
```c++
sensorIzquierdo();
sensorCentro();
sensorDerecho();
```

**Utilizando seguidor análogo (0 a 1023):**
```c++
sensorIzquierdoA();
sensorCentroA();
sensorDerechoA();
```

**Ultrasonido:**
```c++
medirDistancia();
```

---

> [!NOTE]
> La pantalla tiene una programación en la librería que permite que el contenido se adapte respecto a la cantidad de palabras en la pantalla. Entendamos x como horizontal e y como vertical, al igual que un plano cartesiano. Entendamos que si algo va en comillas dobles ( "" ) hablamos de un texto, y sin comillas hablamos de una variables [VÁLIDO PARA ESTE CASO DE LA PANTALLA].

> [!IMPORTANT]
> Borrar la pantalla en el void setup para borrar el texto de inicio del robot. Además de utilzar si el texto de la pantalla es cambiante en el void loop.

**Borrar Pantalla:**
```c++
borrar();
```

**Escribir con texto:**
```c++
escribir(x,y,"Hola Mundo");
```

**Escribir con variable:**
```c++
escribir(x,y,variable);
```

---

> [!TIP]
> Verifica que los servomotores puedan moverse sin mayor dificultad con movimientos suaves con **EL ROBOT APAGADO**. Es probable que algunos no se muevan con código, pero no importa.

**Servo Si (Arriba a abajo):**
```c++
servoSi(); // Posición entre 5° a 85°
```

**Servo No (Izquierda a derecha):**
```c++
servoNo(); // Posición entre 5° a 175°
```

**Servo Golpe (Garra):**
```c++
servoGolpe(); // -1 (Izquierda) ; 0 (Centro) ; 1 (Derecha)
```

---

> [!NOTE]
> Estos son funciones adicionales para procesos específicos.

```c++
apagar(); // Apaga el robot (No se mueve, ni responde)
pausa(); // Realiza por X tiempo la acción de arriba (Tiempo en milisegundos)
```

En el siguiente apartado hay algunos ejemplos de uso general.