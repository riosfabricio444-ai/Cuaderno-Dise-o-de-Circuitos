<div align="center">

# SEMANA 9:
## 📖Análisis y diseño de circuitos secuenciales sincrónicos. Máquinas de estados finitos:modelos de Moore y de Mealy.

</div>

### ⚡Análisis y diseño de circuitos secuenciales sincrónicos

El análisis y diseño de circuitos secuenciales sincrónicos constituye el fundamento arquitectónico de la electrónica digital contemporánea, ya que introduce una memoria gobernada por el tiempo dentro de sistemas que, de otro modo, serían meros transformadores instantáneos de señales. A diferencia de la lógica combinacional, cuya respuesta depende exclusivamente de la configuración presente en sus entradas, un circuito secuencial sincrónico articula el pasado relevante con el estímulo actual mediante elementos de almacenamiento como flip-flops D, JK, T o SR cuya actualización se subordina a los flancos de una señal de reloj común. Esa disciplina temporal impone un orden riguroso sobre los retardos de propagación, los márgenes de establecimiento y retención y las asimetrías de ruta, neutralizando carreras indeseadas y ofreciendo una base predecible tanto para la simulación como para la síntesis en hardware programable. En su vertiente analítica, desanda el camino desde una topología ya materializada hacia tablas de transición, grafos y cronogramas para revelar ciclos o bloqueos; en su vertiente de diseño, parte de una especificación abstracta para depurar estados equivalentes, asignar codificaciones coherentes, derivar ecuaciones de excitación y consolidar una implementación mínima y verificable.

**Ejemplo:**

Un contador síncrono binario de 3 bits implementado con tres flip-flops tipo D conectados a una misma señal de reloj (CLK). En el análisis, se parte del diagrama ya cableado para deducir las ecuaciones de entrada (D_0 = Q_0, D_1 = Q_1 \ Q_0, D_2 = Q_2 \(Q_1 \Q_0)) y comprobar que la secuencia avanza ordenadamente de 000 hasta 111 antes de reiniciarse; en el diseño, se parte del requisito funcional de contar en orden ascendente, se construye la tabla de excitación, se simplifican las funciones booleanas mediante mapas de Karnaugh y finalmente se obtiene el mismo circuito optimizado.

<img width="1344" height="756" alt="image" src="https://github.com/user-attachments/assets/30780219-3be8-4ab9-b365-91410cd74a92" />


### ⚡Máquinas de estados finitos (FSM)

Las máquinas de estados finitos elevan esa práctica a un lenguaje formal de computación acotada, al condensar una historia potencialmente indefinida de eventos en un repertorio discreto y manejable de configuraciones internas. Al separar la unidad de control de la ruta de datos, permiten razonar sobre protocolos, transiciones, condiciones de reinicio y prioridades operativas con una claridad estructural que resulta decisiva al escalar desde ejercicios académicos hasta sistemas embebidos complejos.

**Ejemplo:** 

El controlador de un semáforo de intersección. En lugar de recordar cuántos segundos han transcurrido desde el inicio del día, la máquina resume su situación en un conjunto finito de estados Verde, Amarillo y Rojo y avanza de uno a otro únicamente cuando se cumple una condición de transición, como la expiración de un temporizador o la activación de un sensor peatonal.

<img width="1344" height="756" alt="image" src="https://github.com/user-attachments/assets/0d7911e6-3598-4686-9273-87aa392f9ef9" />


### ⚡Modelo de Moore

El modelo de Moore encarna una sensibilidad sobria y defensiva frente al entorno, ya que ancla la salida exclusivamente en el estado presente de la máquina. Al prescindir de un acoplamiento combinacional directo entre las entradas externas y las líneas de salida, ofrece una notable inmunidad frente a transitorios espurios o glitches, facilita la lectura limpia de las fases del sistema y simplifica las interfaces hacia otros módulos, aun cuando esa elegancia eléctrica suela exigir un mayor número de estados y un compás de latencia adicional.

**Ejemplo:** 

Un detector de la secuencia 101 construido bajo el enfoque de Moore. La máquina necesita cuatro estados (S_0: inicio, S_1: se recibió 1, S_2: se recibió 10, S_3: se recibió 101), y la salida vale 1 únicamente mientras el circuito permanece en el estado S_3, independientemente de cuál sea el valor del bit que llegue en el instante siguiente; así, la señal de detección solo se eleva tras el flanco de reloj que consolida la entrada al estado final.

<img width="1344" height="756" alt="image" src="https://github.com/user-attachments/assets/184ea715-3389-456a-b360-c150ab3ff555" />


### ⚡Modelo de Mealy

El modelo de Mealy, en cambio, privilegia la inmediatez y la compacidad al permitir que la salida nazca de la conjunción entre el estado actual y las entradas vigentes en ese instante. Esta arquitectura suele reducir el repertorio de estados necesarios y permite responder dentro del mismo ciclo de reloj a señales de control o sincronización, si bien abre un camino combinacional más expuesto a perturbaciones transitorias que conviene domesticar cuando el diseño lo exige mediante registro sincrónico.

**Ejemplo:** 

Un detector de la secuencia 101 construido bajo el enfoque de Moore. La máquina necesita cuatro estados (S_0: inicio, S_1: se recibió 1, S_2: se recibió 10, S_3: se recibió 101), y la salida vale 1 únicamente mientras el circuito permanece en el estado S_3, independientemente de cuál sea el valor del bit que llegue en el instante siguiente; así, la señal de detección solo se eleva tras el flanco de reloj que consolida la entrada al estado final.

<img width="1344" height="756" alt="image" src="https://github.com/user-attachments/assets/09da11a4-669f-455e-84e7-5516f9a8bcc7" />

### ✅Conclusión

En conclusión, lo que comprendí de este tema es que el análisis y diseño de circuitos secuenciales sincrónicos me permite ir más allá de la lógica combinacional al incorporar memoria regulada por una señal de reloj común, garantizando estabilidad temporal, ausencia de carreras críticas y un comportamiento determinista tanto al estudiar circuitos existentes como al proyectar sistemas nuevos. Asimismo, entendí que las máquinas de estados finitos (FSM) me brindan el marco formal ideal para organizar la lógica de control en un conjunto discreto de estados, y que la elección entre sus modelos responde directamente a las prioridades del diseño: con Moore priorizo la robustez y la limpieza de la señal al depender únicamente del estado presente (evitando glitches a cambio de más estados y un ciclo de latencia), mientras que con Mealy logro una implementación más compacta y una respuesta inmediata al vincular la salida tanto al estado como a la entrada actual, herramientas fundamentales para diseñar hardware digital eficiente, predecible y escalable.

### 🤖Declaración de IA

Declaro que en la elaboración de este informe utilicé la herramienta de inteligencia artificial Gemini como apoyo para redactar, estructurar y depurar ideas sobre el análisis y diseño de circuitos secuenciales sincrónicos, las máquinas de estados finitos y los modelos de Moore y de Mealy, así como para orientar la síntesis de los ejemplos y esquemas visuales trabajados. Todo el contenido final, las ecuaciones, las conclusiones y la verificación técnica fueron revisados, comprendidos y asumidos bajo mi responsabilidad académica.

