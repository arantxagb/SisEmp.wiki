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

In this first video, we can observe the initialization of the board. The initial action is to display the message "loading..." while blinking an LED three times. Subsequently, the message changes to "out of service." Once this occurs, the program checks for the presence of someone in front (the "WAITING FOR CUSTOMER" message is not visible because I am present), followed by displaying the temperature and humidity for 5 seconds. After this sequence, navigation through the drink list is possible, as shown in the video. The user can choose a beverage. Finally, after the "REMOVE DRINK" message, the program checks for a customer and restarts the process.

[Link to the first video](https://github.com/arantxagb/SisEmp/assets/92941311/c0b784ed-dac5-4a9e-908e-e16cadd34c33)

In this video, we demonstrate that pressing the button for 2-3 seconds during any of the aforementioned steps resets the program, returning to the customer check point.

[Link to the second video](https://github.com/arantxagb/SisEmp/assets/92941311/95a3e547-f715-4ebf-b45a-0c53446b6870)

Now, by pressing the button for more than 5 seconds, our program enters administrator mode (both LEDs light up). In this mode, there is another list of things to review, such as various sensors, the elapsed time the board has been on, etc. Moving the joystick to the left returns to the main menu. One administrative action is changing the prices of items; to save the new price, press the joystick, and to cancel and go back, simply move the joystick to the left.

[Link to the third video](https://github.com/arantxagb/SisEmp/assets/92941311/c8c41f9d-ed96-4222-8dae-734c20d7834c)

In this video, if we press the button for more than 5 seconds in administrator mode, it returns to the customer section.

[Link to the fourth video](https://github.com/arantxagb/SisEmp/assets/92941311/fb30a6e9-d73d-4523-a201-bf8e75ec349a)

Here, we can see how the ultrasonic sensor works to wait for the customer.

[Link to the fifth video](https://github.com/arantxagb/SisEmp/assets/92941311/014adaf9-c8dd-4203-a095-0a75fea6db14)

Finally, in this video, we observe how the price change works from administrator mode to customer mode.

[Link to the sixth video](https://github.com/arantxagb/SisEmp/assets/92941311/c2ae2625-a863-4440-b2b1-091bca04e355)
