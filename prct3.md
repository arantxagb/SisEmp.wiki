**The vending machine**

**Welcome to the Third Practice of Embedded Systems and Real-Time. In this practice, we will tackle the challenge of programming a vending machine.**

Obviously, we don't have a full-sized vending machine, but we'll emulate its behavior with the help of an Arduino board and a couple of additional elements that we'll explain below.

**Arduino Board:**

![Arduino Board](https://github.com/arantxagb/SisEmp/assets/92941311/5bb491ce-1a8c-48c8-9883-ed3b864df891)

Arduino boards, like the R3 version, are based on 8-bit AVR microcontrollers from the Atmel family, such as ATmega8, ATmega168, ATmega328, ATmega1280, and ATmega2560. The R3 board includes additional components for easy programming and use, like USB connectivity, voltage regulator, and analog/digital pins, making it a versatile and affordable choice for electronics projects.

**Ultrasonic Sensor:**

![Ultrasonic Sensor](https://github.com/arantxagb/SisEmp/assets/92941311/7ba22729-ea51-4e90-b489-59f2b6ebe57c)

The ultrasonic sensor measures distances to objects using a technique similar to SONAR. It emits sound pulses at specific frequencies, around 40 kHz, and calculates the time it takes to receive the echo of these pulses bouncing off an object. This time of flight of the reflected sound allows determining the distance between the device and the object in question.

**Temperature/Humidity Sensor (DHT11):**

![Temperature/Humidity Sensor](https://github.com/arantxagb/SisEmp/assets/92941311/aec36799-79ef-41ae-99d9-1d9f1474281a)

This sensor detects and measures temperature and humidity in the environment. It uses a thermistor to measure temperature and a hygrometer to measure humidity. The sensor converts these measurements into digital signals that can be easily read and used by microcontrollers like Arduino to monitor environmental conditions.

**LCD Display:**

![LCD Display](https://github.com/arantxagb/SisEmp/assets/92941311/62dbf82d-3097-489b-bcde-173fda43ecd3)

A Liquid Crystal Display (LCD) modulates light through liquid crystals that respond to electrical changes. These liquid crystals align to allow or block the passage of light, creating visible segments forming characters and graphics on the screen. Information is displayed when an electric current activates the corresponding pixels, and the backlight, if present, illuminates the screen to improve visibility.

**Joystick:**

![Joystick](https://github.com/arantxagb/SisEmp/assets/92941311/ff57eff0-c200-4515-9673-ed582c7768d2)

An Arduino joystick operates through potentiometers generating analog signals proportional to the position of the X and Y axes and a button producing a digital signal. When the joystick moves, the potentiometers change their resistance, and Arduino reads these variations to determine the position on each axis. The button is read as a high or low state. These values are used in the code to control devices or make decisions based on joystick input.

**Button and LEDs:**

Additionally, we have a button for hardware interrupts and two LEDs to explain the machine's state.

**Watchdog Timer:**

The watchdog is a safety timer that automatically restarts the microcontroller if it doesn't receive a signal within a specific interval. It prevents program crashes, ensuring continuous operation and improving system robustness.

**Threads Library:**

The threads library in Arduino allows us to work as if we had multiple CPUs, enabling us to perform several tasks simultaneously in a single-core system.

**Timer1 in Arduino:**

Timer1 is used for time-related functions, such as measuring time, generating interruptions at specific intervals, and controlling Pulse Width Modulation (PWM) to adjust output speed.

**Now, we will proceed with videos demonstrating the proper operation of the machine**

En este primer video podemos apreciar como se enciende la placa, siendo lo primero que hace poner el mensaje de "cargando..." a la vez que parpadea un led 3 veces y después el mensaje cambia a "de servicio". Una vez que eso sucede, el programa comprueba que haya alguien en frente (no se ve el mensaje de "ESPERANDO CLIENTE" porque estoy yo) y después muestra la temperatura y humedad durante 5 segundos. Una vez ha pasado todo esto, podemos navegar por la lista de bebidas como se ve en este video y elegir la bebida que queremos. Al final, despues del mensaje "RETIRE BEBIDA" nuestro programa vuelve a comprobar si hay cliente y empezar de nuevo con el proceso.

https://github.com/arantxagb/SisEmp/assets/92941311/c0b784ed-dac5-4a9e-908e-e16cadd34c33

En este video comprobamos que si pulsamos el botón entre 2-3 segundos en medio de la ejecucion de cualquiera de los pasos anteriores, se resetea el programa y vuelve al punto de comprobar si hay cliente.

https://github.com/arantxagb/SisEmp/assets/92941311/95a3e547-f715-4ebf-b45a-0c53446b6870

Ahora, vemos como pulsando el boton durante mas de 5 segundos nuestro programa entra en modo de administrador