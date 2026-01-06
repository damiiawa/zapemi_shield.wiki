> [!WARNING]
> Hice estos ejemplos sin probarlos en el robot físico, pero debería funcionar en la teoría. Recuerden adaptar según el código.

> [!NOTE]
Si utilizo 3 puntos `...` simboliza que puede o no haber algo antes o después, para no escribir todo el código.

**Funciones de movimiento:** Ejemplo de avanzar por 1,5 segundos ; retroceder 0,5 segundos ; girar a la izquierda y derecha por 1 segundo independiente ; Detener luego de cada acción, y apagar al final.

```c++
...
void loop(){
avanzar(120);
pausa(1500);

detener();
pausa(300);

retroceder(120);
pausa(500);

detener();
pausa(300);

izquierda(255);
pausa(1000);

detener();
pausa(300);

derecha(255);
pausa(1000);

apagar();

}
```

**Seguidor de línea digital (Solo centro central):**

```c++
int centro; // Variable global arriba del void setup
...
void loop(){

centro = sensorCentro();

if(centro == 0){
   avanzar(40,180);
} else {
   avanzar(180,40);
}

// Misma lógica para analógico, solo que usamos > y <. Si es mayor el umbral, es negro, sino es blanco.
// Misma lógica para los demás sensores, solo es cosa de ir cuadrando velocidades y estados de 0 y 1.
}
...
```

**Leer umbral analógico (2 formas, con monitor serial o pantalla)**
```c++
int centroA;
...
void loop(){

centroA = sensorCentroA();

// Opción 1: Monitor Serial
Serial.println(centroA);

// Opción 2: Pantalla
escribir(0,0,centroA);
pausa(500);
borrar();
}
```

**Ultrasonido y pantalla por estado de cercanía:**
```c++
int ultrasonido;
...
void loop(){
ultrasonido = medirDistancia();

if(ultrasonido <= 8){
escribir(0,0,"Objeto cercano");
pausa(500);
borrar();
} else if(ultrasonido > 8 && ultrasonido <= 15){
escribir(0,0,"Objeto un poco lejos");
pausa(500);
borrar();
} else if(ultrasonido > 15){
escribir(0,0,"Objeto lejano");
pausa(500);
borrar();
}
}
```