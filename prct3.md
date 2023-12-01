Bienvenidos a la tercera practica de sistemas empotrados y de tiempo real. En esta práctica nos estaremos enfrentando al problema de programar una máquina expendedora.

Obviamente no contamos con una de tamaño real, pero vamos a emular su comportamiento con la ayuda de una placa arduino y un par de elementos mas que explicaremos a continuacion. 

Primero, obviamente, la placa:

![image](https://github.com/arantxagb/SisEmp/assets/92941311/5bb491ce-1a8c-48c8-9883-ed3b864df891)

Las placas Arduino, como la versión R3, están basadas en microcontroladores AVR de 8 bits de la familia Atmel, como el ATmega8, ATmega168, ATmega328, ATmega1280 y ATmega2560. La placa R3 incluye componentes adicionales para facilitar la programación y el uso, como conexión USB, regulador de voltaje y pines analógicos/digitales, convirtiéndola en una opción versátil y asequible para proyectos de electrónica.

Ahora hablaremos de los sensores que tenemos, entre ellos, el ultrasonidos:

![image](https://github.com/arantxagb/SisEmp/assets/92941311/7ba22729-ea51-4e90-b489-59f2b6ebe57c)

El sensor mide distancias a objetos utilizando una técnica similar a la del SONAR. Emite pulsos de sonido a frecuencias específicas, aproximadamente alrededor de 40 kHz, y calcula el tiempo que tarda en recibir el eco de estos pulsos, que se produce al rebotar en un objeto. Este tiempo de vuelo del sonido reflejado permite determinar la distancia entre el dispositivo y el objeto en cuestión.

También contamos con un sensor temperatura/Humedad DHT11:

![image](https://github.com/arantxagb/SisEmp/assets/92941311/aec36799-79ef-41ae-99d9-1d9f1474281a)

Es un sensor que detecta y mide la temperatura y la humedad en el ambiente. Utiliza un termistor para medir la temperatura y un higrómetro para medir la humedad. El sensor convierte estas mediciones en señales digitales que pueden ser fácilmente leídas y utilizadas por microcontroladores como Arduino para monitorear las condiciones ambientales.

Contamos además con un LCD:

![image](https://github.com/arantxagb/SisEmp/assets/92941311/62dbf82d-3097-489b-bcde-173fda43ecd3)

Un LCD (Liquid Crystal Display o pantalla de cristal líquido) funciona al modular la luz a través de cristales líquidos que responden a cambios eléctricos. Estos cristales líquidos se alinean para permitir o bloquear el paso de la luz, creando así segmentos visibles que forman caracteres y gráficos en la pantalla. La información se muestra cuando una corriente eléctrica activa los píxeles correspondientes, y la retroiluminación, si está presente, ilumina la pantalla para mejorar la visibilidad.

Para movernos por las distintas opciones usamos el joystick:

![image](https://github.com/arantxagb/SisEmp/assets/92941311/ff57eff0-c200-4515-9673-ed582c7768d2)

Un joystick para Arduino opera mediante potenciómetros que generan señales analógicas proporcionales a la posición de los ejes X e Y, y un botón que produce una señal digital. Cuando el joystick se mueve, los potenciómetros cambian su resistencia, y Arduino lee estas variaciones para determinar la posición en cada eje. El botón se lee como un estado alto o bajo. Estos valores se utilizan en el código para controlar dispositivos o tomar decisiones en función de la entrada del joystick.

Finalmente contamos con un boton y dos leds. El botón nos sirve para las interrupciones hardware y los leds nos ayudan a explicar el estado de la máquina.

Además, a nivel software hemos implementado threads, timer1 y hemos configurado el watchdog.

El watchdog es un temporizador de seguridad que reinicia automáticamente el microcontrolador si no recibe una señal dentro de un intervalo específico. Sirve para prevenir bloqueos o fallas en el programa, asegurando la continuidad de la operación y mejorando la robustez del sistema.

La librería threads en Arduino nos sirve para trabajar como si tuvieramos varias cpus, pudiendo así hacer varias tareas a la vez, pero en un sistema monocore.

Timer1 en Arduino se utiliza para funciones temporales, como medir el tiempo, generar interrupciones en intervalos específicos y controlar la modulación de ancho de pulso (PWM) para ajustar la velocidad de salida. 




