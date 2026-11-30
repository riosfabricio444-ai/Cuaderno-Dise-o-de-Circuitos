<div align="center">

# UNIDAD 2
### Análisis de lógica combinacional con diseño clásico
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


