# Práctica 4: Coche Siguelineas

## Indice
1. [Introducción y Arquitectura del Sistema](#1-introducción-y-arquitectura-del-sistema)
2. [Implementación Tareas y Funciones](#2-implementación-tareas-y-funciones)
3. [Control_de_seguimiento_de_linea](#3-control-de-seguimiento-de-línea)
4. [Problemas_encontrados_y_soluciones](#4-Problemas-encontrados-y-soluciones)
5. [Problemas encontrados y soluciones](#5-problemas-encontrados-y-soluciones)
5. [Demostración](#5-demostración)

---

## 1. Introducción y Arquitectura del Sistema
El coche siguelineas lo baso principalmente en tres tareas por orden de importancia le asigno la prioridad:
- FollowLine (prioridad 3, pila de 160): lee los sensores y controla los motores. Es la más prioritaria porque de ella depende que el coche no se salga de la línea
- Ultrasonic (prioridad 2, pila de 96): mide la distancia al obstáculo.
- SerialComm (prioridad 1, pila de 128): recibe y envía los mensajes por serie. Es la menos crítica porque un pequeño retraso en un mensaje no afecta a la conducción.

Las variables compartidas entre tareas (obstacle, lost, mqttReady, lastDistance, totalReadings, visibleReadings) están declaradas como volatile.

El coche tiene dos estados de funcionamiento:

Esperando: hasta que el ESP32 manda MQTT_OK, los motores se mantienen parados.
En marcha: sigue la línea hasta que detecta un obstáculo y se detiene.

---

## 2. Implementación Tareas y funciones
Uso xTaskCreate para crear las tres tareas en setup(), y el loop() se queda vacío porque el planificador de FreeRTOS es quien reparte el tiempo.
- TaskFollowLine se ejecuta cada 30 ms y mientras que mqttReady sea false se para los motores y no hace nada más y tambien los para si hay obstacle sino se calcula el error con getError(), suma uno a totalReadings (y a visibleReadings si la línea se ve) y decide donde si lost es true llama a recover() y si es false se calcula las velocidades con getVelocity() y las envia con setMotors() y guarda error_prev.
- TaskUltrasonic cada 60 ms lanza un pulso de 10 µs por TRIG y mide el eco con pulseIn saca la distancia en cm y si está entre 1 y 15 cm pone obstacle = true para que con la inercia frene viene en el espacio de 5 a 8 cm en la media de las iteraiones nos da una distancia de obstaculo de 7 cm. Si pulseIn da timeout, la duración es 0 y no se considera obstáculo. En el ambito del uso de FreeRtos se usa en pulseIn con vTaskSuspendAll() y xTaskResumeAll() para que el planificador no interrumpa la medición del pulso, ya que si cambiase de tarea a mitad de la medida, la duración saldría falsa.
- TaskSerialComm MARCOS RELLENA ESTO
- Funciones auxiliares:
  - setMotor satura cada velocidad a + o - 255 y según el signo de la velocidad cambia el pin de dirección y escribe el PWM en valor absoluto asi se puede dar marcha atrás
  - getError lee los tres sensores, actualiza el LED y la variable lost, y devuelve el error
  - getVelocity calcula las velocidades de cada rueda que explico la implementacion mas abajo
  - recover pues se recupera la linea, implemntacion abajo tambien
  
---

## 3. Control de Seguimiento de Línea

- Para la detección de línea considero que hay línea si alguno de los tres sensores supera el umbral LINE = 750 porque asi puede ser que evite pequeños desperfectos o zona quiza un poco menos oscuras de la cinta y tambien hace que se agarre tan firmemente el centro del robot a cinta negra asi lass curvas las hace de manera mas suelta y fluida porque sino al corregir el error constantemente iria muy mal y poco fluido, asique 750 es el punto medio entre un buen seguimiento y fluidez.

- Para el seguimiento de la linea utilizo un PD proporcional y derivativo y con el uso del error normalizado que con las lecturas de los tres sensores calculo error = 1000 · (L − R) / (L + C + R) porque al dividir entre la suma, el error no depende de la luz ambiente ni de lo oscura que sea la línea, y queda en un rango aproximado de alrededor de 1000 y tambien nos sirve mucho porque un error positivo significa que la línea está hacia la izquierda y uno negativo hacia la derecha. Y el PD que implementro es obvuamente en la velocidad de giro ya asi w = KP · error + KD · (error − error_prev) con KP = 0.4208 y KD = 1.1205. El término proporcional corrige según lo desviado que esté el coche, y el derivativo amortigua los giros bruscos al mirar cómo cambia el error entre iteraciones, la verdad que son números demasiado concretos y especificos pero tras 3 horas probando combinaciones y ajustando por milesimas me di cuenta que asi aproximadamente es la mejor configuracion relacionando seguridad y fiabilidad con velocidad, he sacado estos numeros probando y equivocandome podira bajar un poco la D para mayor velocidad pero en ciertas circunstancias a veces se salia de las curvas entonces bastante peor asique esta configuracion fue mi favorita. 

- En el tema de la velocidad lineal la hice adaptativa, la velocidad base baja cuando el error es grande v = VMAX − (VMAX − VMIN) · |error| / 1000 con VMAX = 255 y VMIN = 245. Así el coche va a máxima velocidad en rectas y frena un poco en las curvas, empecé poniendole velocidades mucho mas bajas inicialmente pero probando y subiendolas poco a poco ajustando el PD vi que incluso a maximas velocidades el robot se desempeñaba perfectamente, la verdad que implemente esta manera de seguir la linea con ese PD y esta V porque lo hice en una practica de otra asignatura y me funciono bastante bien esta logica asique la ajuste a este caso con un robot real ajustando ciertas cosas que no habia en la simulacion que hice, como la velocidad de cada rueda que velLeft = v − w velRight = v + w  para que si w es positivo, la rueda derecha va más rápido que la izquierda y el coche gira hacia la izquierda, que es donde está la línea.

- Para pérdida de línea si ningún sensor supera el umbral, lost pasa a true y el LED se pone rojo. En ese caso no se usa el PD, sino recover(), que gira el coche sobre sí mismo hacia el lado donde se vio la línea por última vez basandose en el error_prev para saber la orientacion de giro si error_prev > 0: setMotors(-155, 235), gira a la izquierda si no setMotors(235, -155) gira a la derecha asique siempre una rueda va hacia delante y la otra hacia atrás. En cuanto un sensor vuelve a ver la línea, se retoma el PD. Mientras la línea está perdida, error_prev no se actualiza, así que conserva el último lado válido

- Porcentaje de línea visible MARCOS RELLENA ESTO

RELLENA



RELLENA

En cada iteración sumo una lectura al total (totalReadings) y otra a las visibles (visibleReadings) si hay línea. El porcentaje 100 · visibleReadings / totalReadings mide lo bien que ha seguido el coche el recorrido.

- Cuando el ultrasonidos detecta un obstáculo, TaskFollowLine detiene los motores y eso marca el final de la vuelta.


---
## 4. Problemas encontrados y soluciones

- Distancias falsas del ultrasonidos: el planificador podía interrumpir la medida de pulseIn. Se resolvió con vTaskSuspendAll() / xTaskResumeAll().
- El coche se salía en curvas al subir la velocidad: se resolvió ajustando KP y KD por prueba y error, sin bajar tanto KD.
- Umbral de línea: con valores bajos detectaba línea en zonas poco oscuras o con suciedad o mas iluminacion, y con valores altos corregía demasiado por fluidez y seguridad me decidi en 750


MARCOS RELLENA ESTO

RELLENA



RELLENA

---

## 7. Demostración
[![Vídeo Circuito](https://img.youtube.com/vi/PUHDav_ZvWg/0.jpg)](https://www.youtube.com/watch?v=PUHDav_ZvWg)
