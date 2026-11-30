<img width="1408" height="768" alt="image" src="https://github.com/user-attachments/assets/289f0cff-fcfe-407f-88ee-956501bcec43" /><div align="center">

# UNIDAD 2
### ANÁLISIS DE LA LÓGICA SECUENCIAL CON DISEÑO CLÁSICO
</div>

---

## 📌 CONTENIDOS

## Semana 5: Selección y codificación de datos: multiplexor, demultiplexor, codificador, decodificador y display de siete segmentos. Implementación de funciones con multiplexor.
### Recuperación de los bloques aritméticos como circuitos construidos a partir del mismo procedimiento de diseño
Los bloques aritméticos, como los sumadores o restadores, y los circuitos de manejo de datos no pertenecen a categorías separadas, sino que se construyen siguiendo exactamente el mismo procedimiento de diseño combinacional. Primero se definen las entradas y salidas del problema, luego se elabora la tabla de verdad para todas las combinaciones posibles, después se obtienen las expresiones booleanas y finalmente se implementa el circuito físico o modular. Retomar este proceso permite comprender que los multiplexores, codificadores o decodificadores se analizan y diseñan bajo las mismas reglas lógicas, cambiando únicamente su finalidad: en lugar de realizar operaciones matemáticas, ahora controlan el flujo y el formato de los datos.

<img width="1408" height="768" alt="image" src="https://github.com/user-attachments/assets/089e3f6a-f688-41d1-b759-7faa748e9aae" />

### Encaminamiento de datos y conversión entre representaciones
Dentro de un sistema digital complejo existen múltiples fuentes de información (como sensores, registros o memorias) y varios destinos que necesitan recibir esos datos en distintos momentos sin que las señales choquen o interfieran entre sí; a esta tarea de dirigir señales por la ruta adecuada según el instante de operación se le conoce como encaminamiento de datos. Por otro lado, convertir entre dos representaciones significa tomar exactamente la misma información y traducirla a otro código o formato sin alterar su significado real, ya sea para reducir la cantidad de líneas de conexión dentro del circuito o para adaptarla a un dispositivo externo que interpreta otro formato, como pasar un valor binario interno a señales luminosas visibles para una persona.

<img width="1408" height="768" alt="image" src="https://github.com/user-attachments/assets/9b6deb2d-7f84-4345-9c59-5962e6ab9042" />

### Multiplexor y demultiplexor como operaciones duales
El multiplexor y el demultiplexor son dos bloques combinacionales complementarios que actúan como conmutadores electrónicos controlados por señales binarias llamadas líneas de selección. El multiplexor (MUX) cuenta con varias entradas de datos (2^n) y una sola salida; su función es actuar como un selector de canal que evalúa el código binario presente en sus líneas de selección (n) y deja pasar únicamente la entrada correspondiente hacia esa única salida. Por su parte, el demultiplexor (DEMUX) realiza la operación dual o inversa en el sentido del flujo: recibe un solo dato en su única entrada y, guiándose por el código en las líneas de selección, dirige ese dato hacia una sola de sus múltiples salidas (2^n), manteniendo todas las demás salidas desactivadas.


<img width="1408" height="768" alt="image" src="https://github.com/user-attachments/assets/3161f23c-1a6f-416c-ae9d-2029028692c6" />


### Codificador y decodificador
El codificador y el decodificador son circuitos encargados de traducir información entre líneas individuales y códigos binarios compactos. Un codificador recibe múltiples líneas de entrada (2^n), donde por lo general solo una se activa a la vez para indicar un evento o posición, y entrega como salida un código binario más corto de n bits que identifica exactamente qué línea fue activada, ahorrando cables al transmitir esa información. En sentido contrario, un decodificador recibe un código binario de entrada de n bits y activa una única línea entre sus 2^n salidas posibles, funcionando como un selector de direcciones o estados que convierte un número binario en una señal física sobre una línea específica.

<img width="1408" height="768" alt="image" src="https://github.com/user-attachments/assets/0fa7aca0-6292-4f74-a03c-a31124a3f23f" />

### Decodificador de BCD a siete segmentos y display de siete segmentos
El display de siete segmentos es un dispositivo visual formado por siete diodos LED alargados (identificados como a, b, c, d, e, f, g) dispuestos en forma de ocho para representar dígitos decimales. Como un sistema digital trabaja en binario y no controla directamente cada barra luminosa, se emplea un decodificador BCD a siete segmentos: este bloque recibe un número de 4 bits en código BCD (que representa los dígitos del 0 al 9) y activa automáticamente la combinación exacta de salidas a–g necesaria para iluminar los segmentos correspondientes en el display, ya sea de cátodo común (donde se encienden con 1) o de ánodo común (donde se encienden con 0).

<img width="1408" height="768" alt="image" src="https://github.com/user-attachments/assets/08901025-c271-48bb-9010-1018f91ba4f6" />

### Expansión de bloques funcionales para más entradas
En la práctica, los circuitos integrados o bloques estándar poseen una capacidad fija, como multiplexores de 4 canales o decodificadores de 2 a 4 líneas, pero muchos diseños requieren manejar más entradas o salidas de las que ofrece un solo bloque. La expansión de bloques es la técnica modular mediante la cual se conectan varios bloques pequeños en conjunto, aprovechando líneas de selección adicionales y entradas de habilitación (Enable), para construir un bloque equivalente de mayor capacidad (por ejemplo, unir dos multiplexores 4:1 para formar uno de 8:1), permitiendo escalar el sistema sin rediseñar toda la lógica desde cero.

<img width="1408" height="768" alt="image" src="https://github.com/user-attachments/assets/fc8b630d-c144-45d7-ad2e-15c78a6f4cd4" />

### Implementación de funciones lógicas con multiplexor sin minimización previa
Además de servir para seleccionar canales de datos, un multiplexor de 2^n entradas puede utilizarse como un generador universal de funciones booleanas de n variables sin necesidad de aplicar álgebra de Boole ni mapas de Karnaugh. Esto se logra conectando las n variables de entrada directamente a las líneas de selección del multiplexor, de modo que cada combinación posible de las variables seleccione una entrada de datos distinta (I_0, I_1, \dots, I_{2^n-1}); de esta manera, solo hay que conectar directamente a cada entrada del multiplexor el valor fijo (0 o 1) indicado en la columna de salida de la tabla de verdad para esa fila, obteniendo la función exacta de forma directa.

<img width="1408" height="768" alt="image" src="https://github.com/user-attachments/assets/0bceec3f-b99e-4c19-9d17-b171c5a481d1" />

### Implementación de una función de tres variables con un multiplexor de ocho canales
Cuando se requiere implementar una función lógica que depende de tres variables (A, B, C), existen 2^3 = 8 combinaciones posibles en su tabla de verdad (desde 000 hasta 111). Al utilizar un multiplexor de 8 canales (8:1), las variables A, B y C se conectan a las tres líneas de selección (S_2, S_1, S_0), haciendo que cada combinación binaria elija uno de los ocho canales de entrada (I_0 hasta I_7); en cada uno de esos ocho canales se conecta simplemente 0 (tierra) o 1 (alimentación) según lo que establezca la tabla de verdad en esa fila, asegurando que la salida del multiplexor reproduzca exactamente la función deseada para cualquier entrada.

<img width="1408" height="768" alt="image" src="https://github.com/user-attachments/assets/ab2c7751-e301-4825-bb58-4c4222cbf5c1" />

### Comparación entre la solución con compuertas y la solución con multiplexor
Al resolver un mismo problema lógico comparando ambas alternativas en el diseño con bloques funcionales, se observa una clara diferencia práctica: la solución con compuertas lógicas (AND, OR, NOT) requiere simplificar la expresión previamente y genera un cableado irregular que depende de cada función específica, aunque puede usar menos componentes si la función es muy sencilla. En cambio, la solución con multiplexor elimina el trabajo de minimización, ofrece una estructura uniforme y modular directamente desde la tabla de verdad y permite modificar toda la función lógica con solo reasignar los valores 0 y 1 en las entradas del selector, aunque emplee un bloque completo incluso para funciones simples.

<img width="1376" height="768" alt="image" src="https://github.com/user-attachments/assets/23740ee1-ff5a-4084-a613-8f33f4995d95" />



## Semana 7: Análisis de la lógica Secuencial.

### Circuito combinacional frente a la necesidad de memoria (ejemplo del pulsador alternante)
Un circuito combinacional es aquel cuya salida depende exclusivamente de la combinación de entradas aplicada en ese instante, sin conservar ningún registro de lo ocurrido antes; por eso, si se quita la señal de entrada o se vuelve a aplicar la misma entrada, no sabe en qué estado estaba previamente. Al analizar qué le falta para recordar —usando el ejemplo de un pulsador que debe encender una luz al presionarse una vez y apagarla al presionarse la siguiente—, se evidencia que el circuito necesita guardar su estado actual para que cada nueva pulsación produzca el cambio opuesto respecto a lo que ya estaba encendido o apagado.

<img width="1408" height="768" alt="image" src="https://github.com/user-attachments/assets/ee9c2f72-5206-4f66-8336-1d8072674ecf" />

### Realimentación como mecanismo de memoria y estado prohibido
La realimentación consiste en devolver la salida de una compuerta lógica hacia la entrada de otra (o de ella misma), creando un lazo cerrado que permite sostener un valor lógico (0 o 1) de manera estable incluso después de que la señal de activación desaparezca. Sin embargo, cuando en un circuito realimentado se activan simultáneamente entradas incompatibles que intentan forzar ambos estados opuestos a la vez (como activar Set y Reset al mismo tiempo en un latch básico), se produce el estado prohibido o no válido, en el cual la relación complementaria entre salidas se rompe y el comportamiento posterior se vuelve impredecible o ambiguo al retirar la orden.

<img width="1408" height="768" alt="image" src="https://github.com/user-attachments/assets/27f61d23-a6c2-44c8-ab6e-efb66cc4adcb" />

### Latch SR con compuertas NAND y NOR, y latch D
El latch SR (Set-Reset) es el elemento básico de almacenamiento de 1 bit formado por dos compuertas cruzadas con realimentación: construido con compuertas NOR suele activarse con nivel alto (1), mientras que construido con compuertas NAND responde típicamente a señales activas en bajo (0), permitiendo fijar la salida en 1 (Set), reiniciarla en 0 (Reset), mantenerla o caer en condición prohibida. Para eliminar ese estado prohibido y evitar que ambas entradas se activen a la vez, surge el latch D (Data), que utiliza una sola entrada de datos (D) y una línea de control o habilitación: cuando está habilitado, la salida copia el valor de D, y cuando se deshabilita, congela y conserva ese dato de forma segura.

<img width="1408" height="768" alt="image" src="https://github.com/user-attachments/assets/e177a81c-d72f-48f3-bd98-c77305cbbee4" />

### Señal de reloj, diagrama de tiempos y ciclo de trabajo
Una señal de reloj es una onda cuadrada periódica que alterna regularmente entre nivel alto (1) y nivel bajo (0) para sincronizar cuándo cambian o se leen los estados en un sistema secuencial. El diagrama de tiempos es la representación gráfica de cómo evolucionan las señales de entrada, reloj y salida a lo largo del eje horizontal del tiempo, permitiendo observar con precisión cada transición o cambio de nivel. El ciclo de trabajo (duty cycle) expresa el porcentaje de un período completo en el que la señal de reloj permanece en nivel alto (1) frente al tiempo total del ciclo, determinando la proporción de tiempo en que el pulso está activo.

<img width="1408" height="768" alt="image" src="https://github.com/user-attachments/assets/895dcea1-e812-44d2-9f2e-4d31bf7c0f2a" />

### Tiempos de establecimiento, mantenimiento y propagación
En los circuitos reales no todo ocurre de forma instantánea debido a los retardos físicos de los transistores y compuertas. El tiempo de propagación es el retardo que transcurre desde que cambia una señal válida en la entrada o en el reloj hasta que ese cambio se refleja en la salida del circuito. El tiempo de establecimiento (setup time) es el intervalo mínimo previo al instante activo de control o reloj en el que los datos deben mantenerse estables antes de ser capturados, mientras que el tiempo de mantenimiento (hold time) es el intervalo mínimo posterior a ese instante durante el cual los datos deben seguir estables para que el circuito registre el valor sin errores.

<img width="1408" height="768" alt="image" src="https://github.com/user-attachments/assets/72ae515a-2fcb-4aaf-9c9c-bf0f14276b64" />

### Generación de señal de reloj con el temporizador 555 en configuración astable
El circuito integrado temporizador 555 en configuración astable funciona como un oscilador libre que no necesita una señal externa para dispararse, generando de forma continua una onda cuadrada en su salida. Mediante dos resistencias externas y un capacitor que se carga y descarga cíclicamente entre umbrales internos de voltaje, se controla tanto la frecuencia de oscilación como los tiempos en alto y en bajo, obteniendo así una señal de reloj práctica para pruebas y circuitos secuenciales.


### Trazado del diagrama de tiempos de un latch SR ante una secuencia de entradas
Trazar el diagrama de tiempos de un latch SR consiste en recorrer paso a paso una secuencia dada de valores para S y R sobre el eje temporal, evaluando en cada tramo qué acción corresponde (poner a 1, poner a 0, mantener el estado anterior o marcar condición prohibida) y dibujando la forma de onda resultante de la salida Q (y su complemento Q'). Este ejercicio permite comprobar cómo la salida depende no solo de la entrada actual, sino también de lo que el latch había memorizado en el instante anterior.

### Taller de construcción de diagramas de tiempo y determinación de estados lógicos
En el taller práctico se aplican estos conceptos para construir diagramas de tiempos completos a partir de secuencias de control y determinar los estados lógicos de las señales en distintos instantes de operación. De este modo se conecta la teoría de la memoria y la temporización con el análisis real de circuitos secuenciales, verificando cómo evolucionan los estados y cómo se comportan las señales frente a cambios de entrada o pulsos de control.   Cuando quieras, dime qué número de imagen quieres que te genere.
