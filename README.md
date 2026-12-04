
# 5toAzul-Juan-Maizo
Pensamiento computacional 
clase del 24/09 creación del github 
1. Patrón : por cada arepa adicional, el precio total decrece en 2 Bs. (pasa de aumentar 8, luego 6, luego 4, luego 2 Bs).
2. Fórmula matemática Como el aumento disminuye de manera constante, la relación es de tipo cuadrática: (n es la cantidad de arepas y P el precio total). P(n) = n(11 - n) 
3. Fórmula aplicada P(10) = 1(10) - 10^2 = 110 - 100 = 10 \BsSiguiendo este patrón matemático el precio marginal seguirá bajando y se hará negativo en cierto punto lo demuestra un límite práctico del modelo.
4. Fórmula generalizada Si a = precio, diferencia= (a - 2) y disminuye de 2 en 2. P(n) = (a + 1)n - n^2 

Reflexión:
 ¿Por qué el precio no aumenta siempre lo mismo? Porque se está aplicando un descuento por volumen. Mientras más arepas compra el cliente, menor es el precio por unidad adicional para incentivar ventas al mayor.  
 ¿Qué pasaría si el patrón cambiara? Si el aumento fuera constante (ej. +10 Bs por arepa), el modelo sería lineal (\bm{P = 10n}). Si el patrón no sigue una regla lógica, la automatización del software no podría predecir los precios correctamente y habría pérdidas para el negocio o cobros incorrectos al cliente.
<img width="1080" height="810" alt="IMG_3103" src="https://github.com/user-attachments/assets/d2a8e1a5-680d-447e-a370-f7cf3e7c6054" />
https://www.tinkercad.com/things/bYdopru1TDf-smashing-kieran-lappi/editel?returnTo=https%3A%2F%2Fwww.tinkercad.com%2Fdashboard&sharecode=XyGdzn8THbD7LNEAyrgzodyV8tWQpSlWypxGIDkduU4
// ----- Parte 1: 6 LEDs con pulsador -----
const int boton = 11;
const int leds[] = {2, 3, 4, 5, 6, 9};
const int numLeds = 6;
const unsigned long intervaloLeds = 8000; // 8 segundos

bool activado = false;
bool estadoLeds = LOW;
unsigned long ultimoCambioLeds = 0;

// ----- Parte 2: 2 LEDs con interruptor -----
const int interruptor = 12;
const int ledAzul = 10;
const int ledVerde = 13;
const unsigned long tiempoAlternar = 500; // medio segundo

bool turnoAzul = false;
unsigned long ultimoCambioAlternar = 0;

void setup() {
  pinMode(boton, INPUT_PULLUP);
  pinMode(interruptor, INPUT_PULLUP);
  for (int i = 0; i < numLeds; i++) {
    pinMode(leds[i], OUTPUT);
    digitalWrite(leds[i], LOW);
  }
  pinMode(ledAzul, OUTPUT);
  pinMode(ledVerde, OUTPUT);
}

void ponerLeds(bool estado) {
  for (int i = 0; i < numLeds; i++) {
    digitalWrite(leds[i], estado);
  }
}

void loop() {
  unsigned long ahora = millis();

  // ----- Parte 1 -----
  if (!activado) {
    if (digitalRead(boton) == LOW) {
      activado = true;
      estadoLeds = HIGH;
      ponerLeds(estadoLeds);
      ultimoCambioLeds = ahora;
    }
  } else if (ahora - ultimoCambioLeds >= intervaloLeds) {
    estadoLeds = !estadoLeds;
    ponerLeds(estadoLeds);
    ultimoCambioLeds = ahora;
  }

  // ----- Parte 2 -----
  if (digitalRead(interruptor) == LOW) {
    if (ahora - ultimoCambioAlternar >= tiempoAlternar) {
      turnoAzul = !turnoAzul;
      digitalWrite(ledAzul, turnoAzul);
      digitalWrite(ledVerde, !turnoAzul);
      ultimoCambioAlternar = ahora;
    }
  } else {
    digitalWrite(ledAzul, LOW);
    digitalWrite(ledVerde, LOW);
  }
}

<img width="1809" height="2366" alt="IMG_3104" src="https://github.com/user-attachments/assets/c384b1ed-d389-4499-9723-5c6e215f8a81" />



#include <Servo.h>

// ----- Pines -----
const int PIN_BOTON    = 2;
const int LED_AMARILLO = 7;
const int LED_AZUL     = 6;
const int LED_NARANJA  = 5;
const int PIN_SERVO    = 9;

Servo servo;

int contador = 0;          // cuántas veces se ha presionado el botón
int estadoAnterior = HIGH; // con INPUT_PULLUP: HIGH = suelto, LOW = presionado

void setup() {
 pinMode(PIN_BOTON, INPUT_PULLUP);   // resistencia interna del Arduino, el pulsador no lleva resistencia
 pinMode(LED_AMARILLO, OUTPUT);
 pinMode(LED_AZUL, OUTPUT);
 pinMode(LED_NARANJA, OUTPUT);

 servo.attach(PIN_SERVO);
 servo.write(90);                    // posición inicial: centro

 // Estado inicial: solo el amarillo encendido
 digitalWrite(LED_AMARILLO, HIGH);
 digitalWrite(LED_AZUL, LOW);
 digitalWrite(LED_NARANJA, LOW);
}

void loop() {
 int lectura = digitalRead(PIN_BOTON);

 // Detecta solo el momento en que se presiona (flanco), no mientras se mantiene
 if (estadoAnterior == HIGH && lectura == LOW) {
   contador++;

   if (contador == 1) {
     // 1ra pulsación: amarillo OFF, azul ON, servo 90° antihorario (90 -> 180)
     digitalWrite(LED_AMARILLO, LOW);
     digitalWrite(LED_AZUL, HIGH);
     servo.write(180);
   }
   else if (contador == 2) {
     // 2da pulsación: servo 180° horario (180 -> 0), azul OFF, naranja ON
     servo.write(0);
     digitalWrite(LED_AZUL, LOW);
     digitalWrite(LED_NARANJA, HIGH);
   }
   // Pulsaciones siguientes: no hacen nada (se queda en naranja)

   delay(50); // antirrebote
 }

 estadoAnterior = lectura;
}




https://www.tinkercad.com/things/kV3g5ERUySe/editel?returnTo=%2Fchallenges%2F92ocMLjbUa3-toad-ally-robotic-challenge&sharecode=TgMguRqOH_E0B3EiCcPdt4zcuxjenjKlFEzHxKq4lyg

metas 
repasar
aprender
