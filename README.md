# Práctica 4: Coche Siguelineas

## Indice
1. [Introducción y Arquitectura del Sistema](#1-introducción-y-arquitectura-del-sistema)
2. [Implementación Tareas y Funciones](#2-implementación-tareas-y-funciones)
3. [Control_de_seguimiento_de_linea](#3-control-de-seguimiento-de-línea)
4. [ESP32 y mensajes MQTT](#4-esp32-y-mensajes-mqtt)
5. [Problemas_encontrados_y_soluciones](#5-Problemas-encontrados-y-soluciones)
6. [Demostración](#6-demostración)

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
- TaskSerialComm se ejecuta cada 45 ms, y es la función que se encarga de la comunicación entre la placa Arduino UNO y la ESP32. Su función es leer el mensaje de MQTT_OK que envía la ESP una vez se conecta, así como enviar mensajes dependiendo de lo que haga el robot. Para leer el mensaje de MQTT_OK, leemos caracter a caracter guardándolo en un buffer y si detectamos un salto de línea comparamos el string resultante con "MQTT_OK". Los mensajes que se envían por el cable serie, luego son utilizados por la ESP para generar los MQTT correspondientes.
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

- Para calcular el porcentaje de línea visible, utilizamos dos contadores distintos, totalReadings y visibleReadings. Dentro de TaskFollowLine(), cada iteración de la función, es decir, cada lectura de los sensores, incrementamos el contador de lecturas totales. Y utilizando la condición anterior, si lost es False, se incrementa el contador de lecturas visibles (si no se ha perdido la línea es que la estamos viendo). Hallamos el porcentaje final con una regla de tres: visibleReadings*100/totalReadings.

- Cuando el ultrasonidos detecta un obstáculo, TaskFollowLine detiene los motores y eso marca el final de la vuelta. TaskSerialComm espera 300 ms desde que se detecta el obstáculo para asegurar que el robot se ha detenido y enviar la distancia correcta.


---
## 4. ESP32 y mensajes MQTT

El código de nuestra ESP cuenta con tres funciones principales que se ejecutan en cada iteración del bucle principal.

-maintainConnection(), como dice su nombre, es la que se encarga de la conexión al Wifi y al servidor MQTT. Utilizando Wifi.status() comprobamos el estado de la conexión. Si es la primera iteración o si se pierde la conexión, se llama a Wifi.begin para conectarse. Cada intento de conexión se produce cada 10 segundos, debido a que si no está conectado, pero forzamos una nueva conexión cada iteración, se cortaría antes de poder conectarse. Se hace lo mismo para el servidor MQTT. Si no estaba ya conectado, al conectarse a ambas manda por Serial2 el mensaje MQTT_OK. En caso de que ya estuvieran los dos conectados, cada 30 segundos se manda un mqtt.ping para mantener activa la conexión con MQTT.

-readUno() se encarga de leer lo que llega a través de Serial2, es decir, lo que envía el Arduino. Lee, y procesa lo leído con handleUnoLine(), que se encarga de comparar los strings leídos y construir un mensaje MQTT y otro, dependiendo de lo que haya leído. Leemos a través del puerto serie con Serial2.read(), guardando en un string caracter a caracter. Cuando Serial.read() devuelve un salto de línea significa que el mensaje ha terminado y se procesa.

-Tenemos tres funciones diferentes para construir mensajes, ya que hay tres tipos de mensajes. Uno simple (TEAM_NAME, TEAM_ID, action) , otro que añade el tiempo (TEAM_NAME, TEAM_ID, action, time) y otro que añade un valor númerico, siendo una distancia o el porcentaje de linea visible (TEAM_NAME, TEAM_ID, action, float). Cada una construye el json con sus argumentos y llama a la función publishJson() para que lo envíe. Por tanto, dependiendo de lo que se encuentre en el string que hemos leído (line), se crea un mensaje u otro.

-pingIfNeeded() envía el ping cada 4000 ms. El primero se envía desde handleUnoLine(), en el momento en el que se envía START. Se guarda con milis() ese instante de tiempo en lastPing y dentro de pingIfNeeded() comprobamos en casa iteración si han pasado 4000 ms. Una vez hayan pasado se envía otro y se actualiza lastPing con ese instante de tiempo.

---
## 5. Problemas encontrados y soluciones

- Distancias falsas del ultrasonidos: el planificador podía interrumpir la medida de pulseIn. Se resolvió con vTaskSuspendAll() / xTaskResumeAll().
- El coche se salía en curvas al subir la velocidad: se resolvió ajustando KP y KD por prueba y error, sin bajar tanto KD.
- Umbral de línea: con valores bajos detectaba línea en zonas poco oscuras o con suciedad o mas iluminacion, y con valores altos corregía demasiado por fluidez y seguridad me decidi en 750
- En un principio intentamos aplicar FreeRTOS también en la ESP, para poder realizar los pings de forma periódica y tener una tarea que leyese y crease los mensajes. Al final cambiamos esta decisión, ya que complicaba mucho el código. Al tener una tarea mandando pings, otra mandando otros mensajes, y cada una con periodos diferentes, hacía necesaria una cola para evitar que se sobrescribieran, ya que todos los mensajes se envían al mismo socket. Además, hacía muy complicado coordinar el ping y su periodo con el momento en el que empezaba la vuelta, por lo que aunque cada ping difería en 4000 ms, el primero no salía al principio de la vuelta, por tanto todos los demás se enviaban a destiempo. Para solucionarlo decidimos deshacernos de FreeRTOS en la ESP, y utilizarlo únicamente en la Arduino. Esto simplificó mucho el código y eliminó la necesidad de la cola.
---

## 6. Demostración
[![Vídeo Circuito](https://img.youtube.com/vi/PUHDav_ZvWg/0.jpg)](https://www.youtube.com/watch?v=PUHDav_ZvWg)
